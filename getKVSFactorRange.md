## get KVS Factor Range to JSON
* Description
  * Get KVS factor data by datetime range
  * It maybe time out when you get too much data at once
* API URL
  * https://giipasp.azurewebsites.net/api/kvs/factor/get/range?jsoncallback=?
* Parameter
  * sk
    * Secret key by giip
  * type
    * fixed value "lssn"
  * key
    * Server Number by giip
  * factor
    * KVS Factor
    * ex) MYSQLCHAINLOCK
  * stdt
    * Start date
    * ex) YYYYMMDD
  * endt
    * End date
    * ex) YYYYMMDD
  * otype
    * Output type
    * ex) json

### example
```shell
# Get System Variables =========================================
sk="<your secret key>"
key="111"
factor="DISKUSAGE"
stdt="20180101"
endt="20180102"

# Send to API Server =========================================
qs="sk=$sk&type=lssn&key=$key&factor=$factor&stdt=$stdt&endt=$endt&otype=json"
APIURL="https://giipasp.azurewebsites.net/api/kvs/factor/get/range?$qs"
wget "$APIURL" -O giipAPISYS.txt
```
