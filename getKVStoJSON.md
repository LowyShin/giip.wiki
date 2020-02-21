## Intro

get last 40 rows when you checking attibute on KVS.
If not checked, cannot get it. 

## Verbose

* API URL
  * https://giipasp.azurewebsites.net/api/kvs/attrib/get?jsoncallback=?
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
  * Attrib
    * KVS Attribute
      * ex) THREADS_CONNECTED
  * otype
    * Output type
      * ex) json

### example
```shell
# Get System Variables =========================================
sk="<your secret key>"

# Send to API Server =========================================
qs="sk=$sk"
APIURL="https://giipasp.azurewebsites.net/api/kvs/attrib/get?$qs"
wget "$APIURL" -O giipAPISYS.txt
```

### HTML Sample
* https://github.com/LowyShin/giip/blob/gh-pages/CustomUI/giipKVSGet.html
