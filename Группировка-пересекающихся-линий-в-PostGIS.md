Предположим, у нас есть таблица, определённая следующим образом:

```sql
CREATE TABLE lines ( id integer primary key, geom geometry(linestring) );
```

Для группировки пересекающихся линий создадим хранимую процедуру:

```sql
CREATE OR REPLACE FUNCTION find_intersected(integer) returns integer[] AS
$$
WITH RECURSIVE lines_r AS (
  SELECT ARRAY[id] AS idlist, geom, id
  FROM lines 
  WHERE id = $1
  UNION ALL
  SELECT array_append(lines_r.idlist, lines.id) AS idlist, 
         lines.geom AS geom, 
         lines.id AS id
  FROM lines, lines_r
  WHERE ST_Intersects(lines.geom, lines_r.geom)
  AND NOT lines_r.idlist @> ARRAY[lines.id]
)
SELECT 
  array_agg(id) AS idlist
  FROM lines_r
$$ 
LANGUAGE 'sql';
```

Пример её использования (тоже используется рекурсивный запрос):

```sql
WITH RECURSIVE groups_r AS (
  (SELECT find_intersected(id) AS idlist, 
          find_intersected(id) AS grouplist, 
          id FROM lines WHERE id = 1)
  UNION ALL
  (SELECT array_cat(groups_r.idlist,find_intersected(lines.id)) AS idlist,
         find_intersected(lines.id) AS grouplist,
         lines.id
  FROM lines, groups_r
  WHERE NOT idlist @> ARRAY[lines.id]
  LIMIT 1)
)
--SELECT id, grouplist FROM groups_r;
SELECT groups_r.id, ST_AsText(ST_Union(lines.geom)) FROM groups_r, lines GROUP BY groups_r.id;
```

Данный подход взят [отсюда](http://gis.stackexchange.com/a/94228/3420), только `ST_Touches` заменён на `ST_Intersects`.