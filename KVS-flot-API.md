## KVS flot API

* API Name
 * KVS Put
* URI
 * http://giipapi.littleworld.net/API/kvs/flot/get
* Input Parameter
 * at varchar(100)
   * Access Token from giip Secret key management page.
 * type varchar(32)
   * Fixed character "lssn"
    * Logical Server identity number (You can see logical server detail page). This version only can use "lssn"
 * key varchar(100)
   * Put lssn logical server identity number.
    * You can see from logical server detail page.
 * factor varchar(32)
   * Checking unit name. Factor is same as category
 * value nvarchar(4000)
   * You can input any data by standard JSON type

* Example (URL)
```bash
http://giip01.littleworld.net/api/kvs/flot/get?at=390eaf37dbc69998aae2bd66bdf383c49158c38f7986ce0bbc&type=lssn&key=70901&factor=CONNECTIONCOUNT&attrib=ESTABLISHED&otype=flot
```
* Example (Shell Script)
```shell
sk="fkewjfkelwjkfjwel"
type="lssn"
key="55"
factor="NetworkTraffic"
value="[{\"NIC Name\":\"eth0\",\"Out bound\":30000},{\"NIC Name\":\"eth1\",\"Out bound\":10000}]"
qs="sk=$sk&type=$type&key=$lssn&factor=$factor&value=$valueJSON"
wget "http://giip.littleworld.net/API/kvs/put?$qs"
```

* Example (PHP)
```php
sk="fkewjfkelwjkfjwel";
type="lssn";
key="55";
factor="NetworkTraffic";
value="[{\"NIC Name\":\"eth0\",\"Out bound\":30000},{\"NIC Name\":\"eth1\",\"Out bound\":10000}]";
qs="sk=$sk&type=$type&key=$lssn&factor=$factor&value=$valueJSON";

$url = "http://giip.littleworld.net/API/kvs/put?$qs";
$curl = curl_init($url);
$options = array(
  //HEADER
  CURLOPT_HTTPHEADER => array(
      'Accept: application/json',
  ),
  //Method
  CURLOPT_POST => true,//POST
  //body
  CURLOPT_POSTFIELDS => http_buid_query($post_args), 
);

//set options
curl_setopt_array($curl, $options);
// request
$result = curl_exec($curl);

echo $result;
```
