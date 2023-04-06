[⇒KVS[ko]](https://github.com/LowyShin/giipdoc-ko/wiki/KVS) 

### Intro

You can put any information into giip KVS through RESTful API.

![Sample KVS](https://github.com/LowyShin/giip/blob/gh-pages/images/v2/giip-ss-20200325-kvs.png)

Any data format you have, giip can show Logical Server Detail page or KVS by historically. 

Although any ITSM or management solutions can not support, we can show it!

You may make a graph your sales statistics, or service ranking, and so on.

If you want, put to giipKVS your data!

* [KVS put API Spec](KVS-put-API)


### Examples
* Shell Script
 * [Put Process stat to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutProcChk.sh)
 * [Put Disk usage to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutDiskUsageLinux.sh)
 * [Put Connection count from netstat to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutNetstatConnCnt.sh)
 * [Put lsyncd status from ps -ef command to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutProcChk_lsyncd.sh)
 * [Put nginx status from ps -ef command to giip KVS](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutProcChk_nginx.sh)
 * [Put old lsync log files list to giip KVS and delete it](https://github.com/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutExecDelFiles)

