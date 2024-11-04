### Specification

* URI
  * /server/create
* Method
  * POST
* Input Parameter
  * at (Required)
  * lsUsage (Optional)
  * lsHostName (Optional)
  * csn (Required)
  * cgSn(Required)
* Output Value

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