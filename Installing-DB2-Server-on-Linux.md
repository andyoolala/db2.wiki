## Install db2 database main program

1. Get package and untar it
```
$ tar -zxvf DB2_AESE_PVU_11.1_Svr_Linux_86-64.tar.gz
```
2. Check installation prerequisites

```
$ ./db2prereqcheck -v ${target version} -i
```

3. Install Db2 database product
```
$ cd server_aese_c
$ ./db2_install
```

## Install fixpack
1. Get package and untar it
```
$ tar -zxvf v11.1.4fp7_linuxx64_universal_fixpack.tar.gz
```
2. Check installation prerequisites
```
$ cd universal
$ ./db2prereqcheck -v 11.1.4.7 -i
DBT3533I  The db2prereqcheck utility has confirmed that all installation prerequisites were met.
```
3. Install Db2 fixpack
```
$ ./installFixPack -b /opt/ibm/db2/V11.1
Do you want to choose a different installation directory for the fix pack? [yes/no]

------------------------------------------------------------------------------------
no
#skip
The execution completed successfully.
```

