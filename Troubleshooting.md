## "Log File has reached its saturation point" DIA8309C Log file was full.

View Primary/secondary logfile status
```
db2pd -db MYDB -logs
```

Find the earliest transaction
```
db2pd -db MYDB -transactions \
| grep -v READ \
| awk 'NR>5 && $0 !~ /Address/  {print $2,$3,$6,$9}' \
| sort -k4 \
| head -5
```

Find source application by AppHandle
```
db2pd -db MYDB -applications | grep <AppHandle>
```

kill the application
```
db2 force application <AppHandle>
```