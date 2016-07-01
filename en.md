English Page

Register manual giip agent to Linux server 
# Add logical server
# Click server label added from logical server listed page
# Add Queue
## add script gathering linux system information
## add script gathering linux NIC information
## add script gathering linux Disk information
## add script gathering linux CPU Usage to KVS
## add script gathering linux Disk Usage to KVS
# Connect to Linux server
## ssh -p 22 root@1.1.1.1
# make giipAgent.sh
## mkdir /usr/local/scripts
## vi /usr/local/scripts/giipAgent.sh
### Click giipAgentLinux02.sh from below logical server detail page
### Copy the text opened window
### Paste copied text into connected vi window
### save and exit
# Add crontab
## crontab -l
## (crontab -l ; echo "# 160701 Lowy, for giip")| crontab -
## (crontab -l ; echo "* * * * * bash --login -c 'sh /usr/local/scripts/giipAgent.sh'")| crontab -
## crontab -l
