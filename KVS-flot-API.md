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
attrib="ESTABLISHED"
otype="flot"
qs="at=$at&type=$type&key=$lssn&factor=$factor&attrib=$attrib&otype=$otype"
wget "http://giip.littleworld.net/API/kvs/flot/get?$qs"
```

* Example (PHP)
```php
at="390eaf37dbc69998aae2bd66bdf383c49158c38f7986ce0bbc"
type="lssn"
key="70901"
factor="CONNECTIONCOUNT"
attrib="ESTABLISHED"
otype="flot"
qs="at=$at&type=$type&key=$lssn&factor=$factor&attrib=$attrib&otype=$otype"

$url = "http://giip.littleworld.net/API/kvs/flot/get?$qs";
$curl = curl_init($url);
$options = array(
  //HEADER
  CURLOPT_HTTPHEADER => array(
      'Accept: application/json',
  ),
  //Method
  CURLOPT_POST => false,//GET???
  //body
  CURLOPT_POSTFIELDS => http_buid_query($post_args), 
);

//set options
curl_setopt_array($curl, $options);
// request
$result = curl_exec($curl);

echo $result;
```
