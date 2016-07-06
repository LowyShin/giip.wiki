## KVS Put API

* API Name
 * KVS Put
* URI
 * http://giip.littleworld.net/API/kvs/put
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
* example
```shell
sk="fkewjfkelwjkfjwel"
type="lssn"
key="55"
factor="NetworkTraffic"
value="[{\"NIC Name\":\"eth0\",\"Out bound\":30000},{\"NIC Name\":\"eth1\",\"Out bound\":10000}]"
qs="sk=$sk&type=$type&key=$lssn&factor=$factor&value=$valueJSON"
wget "http://giip.littleworld.net/API/kvs/put?$qs"
```
