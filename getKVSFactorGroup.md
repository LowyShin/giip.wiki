## /api/kvs/factorgroup/get
* Description
  * Get factor list by logical server
* API URL
  * http://giip.littleworld.net/api/kvs/factorgroup/get?jsoncallback=?
* Parameter
  * sk
    * Secret key by giip
  * type
    * fixed value "lssn"
  * key
    * Server Number by giip
  * otype
    * Output type
    * ex) json

### example
```shell
# Get System Variables =========================================
sk="<your secret key>"
ktype="lssn"
kkey="111"

# Send to API Server =========================================
qs="sk=$sk&type=$ktype&key=$kkey&otype=json"
APIURL="http://giip.littleworld.net/api/kvs/factor/get?$qs"
wget "$APIURL" -O giipAPISYS.txt
```

