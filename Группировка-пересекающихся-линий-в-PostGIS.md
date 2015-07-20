Предположим, у нас есть таблица, определённая следующим образом:

```sql
DROP INDEX IF EXISTS planet_osm_line_underways_way_idx;
DROP TABLE IF EXISTS planet_osm_line_underways;

CREATE TABLE planet_osm_line_underways AS SELECT osm_id, CAST(null AS bigint) AS group_id, way FROM planet_osm_line WHERE highway IN ('footway', 'steps') AND (z_order < 0);
CREATE INDEX planet_osm_line_underways_way_idx ON planet_osm_line_underways USING gist(way);
```

Для группировки пересекающихся линий создадим хранимую процедуру:

```sql
CREATE OR REPLACE FUNCTION underways_intersected(bigint) returns bigint[] AS
$$
WITH RECURSIVE lines_r AS (
  SELECT ARRAY[osm_id] AS idlist, way, osm_id
  FROM planet_osm_line_underways
  WHERE osm_id = $1
  UNION ALL
  SELECT array_append(lines_r.idlist, planet_osm_line_underways.osm_id) AS idlist, 
         planet_osm_line_underways.way AS way, 
         planet_osm_line_underways.osm_id AS osm_id
  FROM planet_osm_line_underways, lines_r
  WHERE ST_Intersects(planet_osm_line_underways.way, lines_r.way)
  AND NOT lines_r.idlist @> ARRAY[planet_osm_line_underways.osm_id]
)
SELECT 
  array_agg(osm_id) AS idlist
  FROM lines_r
$$ 
LANGUAGE 'sql';
```

Пример её использования (тоже используется рекурсивный запрос):

```sql
WITH RECURSIVE groups_r AS (
  (SELECT underways_intersected(osm_id) AS idlist, 
          underways_intersected(osm_id) AS grouplist, 
          osm_id FROM planet_osm_line_underways WHERE osm_id = 114652391)
  UNION ALL
  (SELECT array_cat(groups_r.idlist,underways_intersected(planet_osm_line_underways.osm_id)) AS idlist,
         underways_intersected(planet_osm_line_underways.osm_id) AS grouplist,
         planet_osm_line_underways.osm_id
  FROM planet_osm_line_underways, groups_r
  WHERE NOT idlist @> ARRAY[planet_osm_line_underways.osm_id]
  LIMIT 1)
)
UPDATE planet_osm_line_underways AS underways SET group_id = groups.osm_id
FROM groups_r AS groups
WHERE groups.idlist @> ARRAY[underways.osm_id];
```

Данный подход взят [отсюда](http://gis.stackexchange.com/a/94228/3420), только `ST_Touches` заменён на `ST_Intersects`.

В конце создаём итоговую таблицу с результатами:
```sql
CREATE TABLE planet_osm_line_underways_merged AS 
SELECT group_id, ST_Union(way) AS way FROM
  ( SELECT a.group_id, ST_Intersection(a.way, b.way) AS way
    FROM planet_osm_line_underways AS a, planet_osm_line_underways AS b
    WHERE ST_Intersects(a.way, b.way)
    UNION
    SELECT a.group_id, ST_Difference(a.way, b.way) AS way
    FROM planet_osm_line_underways AS a, planet_osm_line_underways AS b
    WHERE ST_Intersects(a.way, b.way)
  ) AS underways
GROUP BY group_id;
```