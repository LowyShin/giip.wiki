### Specification

* URI
  * /project/create
* Method
  * POST
* Input Parameter
  * at
  * cCode
  * CName
  * cAddrZip
  * cAddr
  * cTel
  * cFax
  * cURL
  * cNote
* Output Value
  * cSn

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