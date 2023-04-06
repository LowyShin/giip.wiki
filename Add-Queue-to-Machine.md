### Specification

* URI
  * `/api/cqe/queue/add`
* Input Parameter
  * sk
    * Secret Key
  * lssn
    * Logical server serial number
  * mssn
    * Queue serial number from your Queue list
  * interval
    * execute interval(minute, >= 1)
  * repeat
    * `on` : repeat each `interval` minute .
    * ` ` : one time run and be deactivated.
  * active
    * `on` : active. it will be run after `startdate`.
    * ` ` : inactive. it is not run any condition.
  * startdate
    * `yyyy/MM/dd HH:mm:ss` : if wrong format, it can not be registered.
* Output Value
  * RstVal
    * 200 : success

### example
```shell
# Get System Variables =========================================
sk="<your secret key>"
lssn="<lssn>"

# Send to API Server =========================================
qs="sk=$sk&lssn=$lssn&mssn=$mssn&interval=$interval&repeat=$repeat&active=$active&startdate=$startdate"
APIURL="https://giipaspi04.azurewebsites.net/api/cqe/queue/add?$qs"
wget "$APIURL" -O giipAPISYS.txt
```
