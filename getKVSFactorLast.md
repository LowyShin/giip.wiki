## getKVStoJSON
* API URL
 * https://giipasp.azurewebsites.net/api/kvs/factor/get?jsoncallback=?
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
 * otype
   * Output type
    * ex) json

### example
```shell
# Get System Variables =========================================
sk="<your secret key>"

# Send to API Server =========================================
qs="sk=$sk&type=lssn&key=111&factor=DISKUSAGE&otype=json"
APIURL="https://giipasp.azurewebsites.net/api/kvs/factor/get?$qs"
wget "$APIURL" -O giipAPISYS.txt
```

### HTML Sample
* https://github.com/LowyShin/giip/blob/gh-pages/CustomUI/giipAPI-getKVSFactorLast.html
