### Specification

* URI
  * /script/update
* Method
  * PUT
* Input Parameter
  * at (Required)
  * mssn (Required)
  * msName
  * msDetail
  * msBody
  * msPer (Optional)
  * msPrice (Optional)
  * msType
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