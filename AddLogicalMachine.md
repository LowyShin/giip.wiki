## Add Logical Machine

* API Name
  * Add Logical Machine
* URI
  * /api/cqe/cqequeueget03.asp
  * method : POST/GET
* Input Parameter
  * sk varchar(100)
    * Secret Key from giip Secret key management page.
  * lssn varchar(100)
    * Put lssn logical server identity number.
      * You can see from logical server detail page.
  * hn varchar(32)
    * Hostname
  * os nvarchar(200)
    * OS name and version from os information
  * df fixed
    * keep character `os` 
  * sv nvarchar(10)
    * script version

* Example (Shell Script)
```shell
sk="<secret key from your service>"
lssn="<logical server sn>"
hn=`hostname`
sv="1.72"
os=`cat /etc/redhat-release`

# Send to KVSAPI Server =========================================
qs="sk=$sk&lssn=$lssn&hn=${hn}&os=$os&df=os&sv=${sv}"
lwAPIURL="https://giipaspi04.azurewebsites.net/api/cqe/cqequeueget03.asp"
if [ $CntProc > 0 ]; then
    curl -k -w '\n' "$lwAPIURL" --data "$qs" -XPOST
fi

```


