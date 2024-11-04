### Specification

* URI
  * /server/update
  * /server/sysinfo/update
  * /server/system/update
* Method
  * PUT
* Input Parameter
  * sk (Required)
  * LSLSSN (Required)
  * LSHostName (Optional)
  * mf (Optional)
  * LSSpecCPU (Optional)
  * LSSpecCPUS (Optional)
  * LSSpecRAMGB (Optional)
  * LSOSVer (Optional)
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