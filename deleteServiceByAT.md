### Specification

* URI
  * /service/delete
* Method
  * DELETE
* Input Parameter
  * at (Required)
  * cgSn (Required)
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