## KVS Put API

* API Name
 * KVS Put
* URI
 * http://giip.littleworld.net/API/kvs/put
* Input Parameter
 * sk
   * Secret Key
 * type
   * "lssn"
     * Logical Server identity number (You can see logical server detail page)
     * This version only can use "lssn"
 * key
   * lssn (fixed)
     * Logical Server identity number
     * Using number
 * factor
   * Checking unit name
 * value
   * data(JSON)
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
