### Specification

* URI
  * /project/detail
* Input Parameter
  * at
  * cSn
* Output Value
  * 
  * 
  * 

"msName": "SCMD20240624154530",
"scdt": "2024-07-13T15:28:56.000Z",
"active": 1,
"interval": 15,
"lastdate": "2024-07-13T15:13:56.000Z",
"repeat": 2,
"LSUsage": "test2_server_usage",
"LSHostName": "test2_server_usage",
"mssn": 6059,
"lssn": 71196,
"mslsn": 8013,
"regdate": "2024-07-13T15:14:47.503Z",
"CName": "refactoring-project-test",
"uname": "deapark123@gmail.com",
"uloginid": "deapark123@gmail.com",
"q_flag": 0

### example
```shell
# Get System Variables =========================================
sk="<your secret key>"
cSn="<cSn>"

# Send to API Server =========================================
qs="at=$sk&cSn=$cSn"
APIURL="https://giipapi.azurewebsites.net/project/detail?$qs"
wget "$APIURL" -O giipAPISYS.txt
```

### HTML Sample
* https://github.com/LowyShin/giip/blob/gh-pages/CustomUI/giipLSvrList.html