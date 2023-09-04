## show audit info

```bash
$ db2audit describe
DB2 AUDIT SETTINGS:

Audit active: "FALSE "
Log audit events: "FAILURE"
Log checking events: "FAILURE"
Log object maintenance events: "FAILURE"
Log security maintenance events: "FAILURE"
Log system administrator events: "FAILURE"
Log validate events: "FAILURE"
Log context events: "NONE"
Return SQLCA on audit error: "FALSE "
Audit Data Path: ""
Audit Archive Path: ""

AUD0000I  Operation succeeded.
```

## initialize db2audit

1. allocate audit buffer size

```bash
$ db2 "update dbm cfg using AUDIT_BUF_SZ 64"
```

2. setup path where audit file stored

```bash
$ db2audit configure datapath ${datapath} archivepath ${archivepath}
```
> do not let the path's space full

## operate db2audit

### Start the audit
```bash
$ db2audit start
```
### Stop the audit
```bash
$ db2audit stop
```
### Reset/Clean-up the configurations
```bash
$ db2audit configure reset
```
- Flush the captured data from the buffer.
```bash
$ db2audit flush
```
##  audit policy 

- create a policy

```bash
$ db2 connect to {DBNAME}
$ db2 "create audit policy AUDSTD categories objmaint status both,secmaint status both,validate status both error type audit"
```

- enable policy on database
```bash
$ db2 "audit database using policy AUDSTD"
```

> this combo is use for audit login / ddl / events

- remove policy from audit object

```bash
$ db2 "audit ${audit object} remove policy"
```

- show audit policies and use
```bash
$ db2 "select * from syscat.auditpolicies"
$ db2 "select * from syscat.audituse"
```

##  audit policy (advanced)

### audit activities of specific table

- create policy
```bash
$ db2 "create audit policy AUDTAB categories execute with data status both error type audit"
```
- enable the policy for specified table
```bash
$ db2 "audit table ${TABLE_NAME} using policy AUDTAB"
```
- disable the policy for specified table
```bash
$ db2 "audit table ${TABLE_NAME} remove policy"
```

### audit activities of user
- create policy
```bash
db2 "create audit policy AUDUSR categories execute with data status both,checking status both error type audit"
```
- enable the policy for specified table
```bash
db2 "audit user ${USER_NAME} using policy AUDUSR"
```
- disable the policy for specified table
```bash
db2 "audit user ${USER_NAME} remove policy"
```
## diagnostic audit record

### archive audit record to files

- Flush data to datapath from the buffer
```bash
$ db2audit flush
```

- archive  file from datapath to archivepath
```bash
$ db2audit archive database {DBNAME}
```

### extract audit files

- extract to text files

```bash
db2audit extract file ${file_name} from files ${audit_file}
```
- extract to text files

- extract to delimited ASCII format

```bash
db2audit extract delasc to ${path} from files ${path} 
```

## See Also

[db2audit - Audit facility administrator tool command](https://www.ibm.com/docs/en/db2/11.1?topic=commands-db2audit-audit-facility-administrator-tool)

[CREATE AUDIT POLICY statement](https://www.ibm.com/docs/en/db2-big-sql/5.0.3?topic=statements-create-audit-policy)

[AUDIT statement](https://www.ibm.com/docs/en/db2-big-sql/5.0.3?topic=statements-audit)


