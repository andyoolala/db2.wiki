## setup hadr database

1.  Create Database & bufferpools on standby instance

```
db2 "create db ${DB_NAME} on ... "

db2 "update db cfg for ${DB_NAME} using LOGFILSIZ 12800"
db2 "update db cfg for ${DB_NAME} using LOGPRIMARY 10"
db2 "update db cfg for ${DB_NAME} using LOGSECOND 20"
db2 "update db cfg for ${DB_NAME} using NEWLOGPATH ... "
db2 "update db cfg for ${DB_NAME} using BLK_LOG_DSK_FUL YES"

db2 "CREATE BUFFERPOOL ${BP_NAME}  SIZE ... PAGESIZE ... "
```

2. Setup primary database
```
db2 update db cfg for ${DB_NAME} using trackmod on
db2 update db cfg for ${DB_NAME} using logindexbuild on
db2 update db cfg for ${DB_NAME} using HADR_LOCAL_HOST ${LOCAL_HOST_IP} 
db2 update db cfg for ${DB_NAME} using HADR_LOCAL_SVC ${LOCAL_HOST_PORT} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_HOST ${REMOTE_HOST_IP} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_SVC ${REMOTE_HOST_PORT} 
db2 update db cfg for ${DB_NAME} using HADR_REMOTE_INST ${REMOTE_HOST_INST} 
db2 update db cfg for ${DB_NAME} using HADR_TIMEOUT 60
db2 update db cfg for ${DB_NAME} using HADR_PEER_WINDOW 0
db2 update db cfg for ${DB_NAME} using HADR_SYNCMODE NEARSYNC
```