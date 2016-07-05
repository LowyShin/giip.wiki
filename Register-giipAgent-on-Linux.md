

Register manual giip agent to Linux server 
* Add logical server
* Click server label added from logical server listed page
* Add Queue
 * add script [gathering linux system information](/LowyShin/giip/blob/gh-pages/giipscripts/sh/getSystemInfoLinux.sh)
 * add script [/LowyShin/giip/blob/gh-pages/giipscripts/sh/getNICInfoLinux.sh](gathering linux NIC information)
 * add script [/LowyShin/giip/blob/gh-pages/giipscripts/sh/getDiskInfoLinux.sh](gathering linux Disk information)
 * add script [/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutNetstatCountLinux.sh](gathering linux Netstat statistics to KVS)
 * add script [/LowyShin/giip/blob/gh-pages/giipscripts/sh/kvsPutDiskUsageLinux.sh](gathering linux Disk Usage to KVS)
* Connect to Linux server
 ssh -p 22 root@1.1.1.1
* make giipAgent.sh
```shell
mkdir /usr/local/scripts
vi /usr/local/scripts/giipAgent.sh
```
* Copy script source
 * Click giipAgentLinux02.sh from below logical server detail page
 * Copy the text opened window
 * Paste copied text into connected vi window
 * save and exit
* Add crontab
```shell
crontab -l
(crontab -l ; echo "# 160701 Lowy, for giip")| crontab -
(crontab -l ; echo "* * * * * bash --login -c 'sh /usr/local/scripts/giipAgent.sh'")| crontab -
crontab -l
```
********