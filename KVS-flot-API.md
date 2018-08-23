## /API/kvs/flot/get
* Description
  * Get factor list by logical server
* API URL
  * `http://giip.littleworld.net/api/kvs/flot/get?at=<access token>&type=lssn&key=70901&factor=<factor>&attrib=<attribute>&otype=json`
* Parameter
  * at
    * Access Token by giip
  * type
    * fixed value "lssn"
  * key
    * Server Number by giip
  * factor
    * Model Schema from Server
  * attrib
    * FieldName from Model Schema
  * otype
    * Output type
    * ex) json


* Example (URL)
```bash
http://giip01.littleworld.net/api/kvs/flot/get?at=390eaf37dbc69998aae2bd66bdf383c49158c38f7986ce0bbc&type=lssn&key=70901&factor=CONNECTIONCOUNT&attrib=ESTABLISHED&otype=flot
```
* Example (Shell Script)
```shell
at="390eaf37dbc69998aae2bd66bdf383c49158c38f7986ce0bbc"
type="lssn"
key="70901"
factor="CONNECTIONCOUNT"
value="[{\"NIC Name\":\"eth0\",\"Out bound\":30000},{\"NIC Name\":\"eth1\",\"Out bound\":10000}]"
qs="sk=$sk&type=$type&key=$lssn&factor=$factor&value=$valueJSON"
wget "http://giip.littleworld.net/API/kvs/flot?$qs"
```

* Example (PHP)
```php
준비중..
```
