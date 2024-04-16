### Get Whole Database object's DDL

```bash
db2look -d ${DB_NAME}  -e -l -o file.out
```
### Get Table's DDL

```bash
db2look -d ${DB_NAME} -z ${TABSCHEMA} -t ${TABNAME} -a -e -x -o file.out
```

```bash
db2look -d ${DB_NAME} -z ${TABSCHEMA} -t ${TABNAME} -e -x -noview -nofed
```