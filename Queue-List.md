### Specification

* URI
  * `https://giipasp.azurewebsites.net/api/cqe/queue/listbylssn?sk=<secret key>&lssn=<lssn>`
* Input Parameter
  * sk
    * Secret Key
  * lssn
    * Logical server serial number
* Output Value
  * mssn
    * script serial number
  * interval
    * queue interval
  * active
    * ativate status
      * 1 : Enabled, 0 : Disabled
  * lastdate
    * Datetime of last executed. (YYYY-MM-DD 24HH:MI:SS)
  * regdate
    * Datetime of Registered. (YYYY-MM-DD 24HH:MI:SS)
  * CName
    * Customer name
  * LSUsage
    * Label of logical server
  * msName
    * Script Name

### example
```shell
# Get System Variables =========================================
sk="<your secret key>"
lssn="<lssn>"

# Send to API Server =========================================
qs="sk=$sk&lssn=$lssn"
APIURL="https://giipasp.azurewebsites.net/api/cqe/queue/listbylssn?$qs"
wget "$APIURL" -O giipAPISYS.txt
```

### HTML Sample
* https://github.com/LowyShin/giip/blob/gh-pages/CustomUI/giipCQEListLSvr.html