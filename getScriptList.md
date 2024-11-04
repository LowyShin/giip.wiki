### Specification

* URI
  * /script/list
* Method
  * GET
* Input Parameter
  * at
  * cSn
  * LSsn
* Output Value
  * msName
  * scdt
  * active
  * interval
  * lastdate
  * repeat
  * LSUsage
  * LSHostName
  * mssn
  * lssn
  * mslsn
  * regdate
  * CName
  * uname
  * uloginid
  * q_flag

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