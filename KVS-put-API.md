## KVS Put API

* API Name
  * KVS Put
* URI
  * /api/kvs/put
  * method : POST/GET
* Input Parameter
  * sk varchar(100)
    * Secret Key from giip Secret key management page.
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

* Example (Shell Script)
```shell
sk="<secret key from your service>"
type="lssn"
key="<logical server sn>"
factor="NetworkTraffic"

# you can change condition for put kvs
CntProc=1

# json body
value="[{\"NIC Name\":\"eth0\",\"Out bound\":30000},{\"NIC Name\":\"eth1\",\"Out bound\":10000}]"

# Send to KVSAPI Server =========================================
qs="sk=$sk&type=lssn&key=$lssn&factor=$factor&value=$valueJSON"
lwAPIURL="https://giipasp.azurewebsites.net/API/kvs/kvsput.asp"
if [ $CntProc > 0 ]; then
    curl -k -w '\n' "$lwAPIURL" --data "$qs" -XPOST
fi

```

* Example (PHP)
```php
sk="<secret key from your service>";
type="lssn";
key="<logical server sn>";
factor="NetworkTraffic";
value="[{\"NIC Name\":\"eth0\",\"Out bound\":30000},{\"NIC Name\":\"eth1\",\"Out bound\":10000}]";
qs="sk=$sk&type=$type&key=$lssn&factor=$factor&value=$valueJSON";

$url = "https://giipasp.azurewebsites.net/API/kvs/put?$qs";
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
