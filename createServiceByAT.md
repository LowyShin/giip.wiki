### Specification

* URI
  * /service/create
* Method
  * POST
* Input Parameter
  * at (Required)
  * CgCode (Required)
  * cSn (Required)
  * cgName (Required)
  * CGDesc (Optional)
* Output Value


### example
```shell
# Get System Variables =========================================
sk="<your secret key>"

# Send to API Server =========================================
qs="sk=$sk"
APIURL="https://giipaspi04.azurewebsites.net/api/lsvr/list?$qs"
wget "$APIURL" -O giipAPISYS.txt
```

### HTML Sample
* https://github.com/LowyShin/giip/blob/gh-pages/CustomUI/giipLSvrList.html