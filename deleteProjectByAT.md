### Specification

* URI
  * /project/delete
* Method
  * DELETE
* Input Parameter
  * at
  * cSn
* Output Value
  * CSn
  * CCode
  * CName
  * CAddrZip
  * CAddr
  * CTel
  * CFax
  * CURL
  * CNote
  * cDeldt
  * cRegdt
  * CntCgsn
  * CntLsvr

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