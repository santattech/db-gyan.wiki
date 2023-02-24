# How to explain a query in oracle

### Example:
* Say for an example
```bash
EXPLAIN PLAN FOR UPDATE Tbl_XYZ SET LONG_WINDOW_COUNT=1, OTHER_MOTO_AVG_SPEED=1, OTHER_MOTO_STD_DEV=1, 
OTHER_MOTO_CONFIDENCE=1, OTHER_MOTO_COUNT=1 WHERE LINK_ID=65423;

```

The output is "Explained"

* Then you have to run the below query to get the output

`select * from table(dbms_xplan.display)`

```bash

Plan hash value: 2796371675
 
-------------------------------------------------------------------------------------------------
| Id  | Operation         | Name                        | Rows  | Bytes | Cost (%CPU)| Time     |
-------------------------------------------------------------------------------------------------
|   0 | UPDATE STATEMENT  |                             |     1 |    45 |     3   (0)| 00:00:01 |
|   1 |  UPDATE           | TBL_XYZ                  |       |       |            |          |
|*  2 |   INDEX RANGE SCAN| I_TBL_XYZ_LINK_ID |     1 |    45 |     2   (0)| 00:00:01 |
-------------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
   2 - access("LINK_ID"=65423)
```