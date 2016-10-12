## getKVStoJSON
* API URL
 * http://giip.littleworld.net/api/kvs/attrib/get?jsoncallback=?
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
APIURL="http://giip.littleworld.net/api/kvs/attrib/get?$qs"
wget "$APIURL" -O giipAPISYS.txt
```

### HTML Sample
* https://github.com/LowyShin/giip/blob/gh-pages/CustomUI/giipKVSGet.html
