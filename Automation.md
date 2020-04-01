## giip Automation

If you want run any jobs on Windows, Linux, Mac, and so on, you may order by remote such as smart phone.

## Preparing for automation

* You need at least 1 customer on giip.
  * See [Customer Management](https://giipasp.azurewebsites.net/view/SMAHTML/CustomerList.asp)
* You need at least 1 service on giip and it generated secret key.
  * See [Service Management](https://giipasp.azurewebsites.net/view/SMAHTML/ServiceList.asp)
* You need at least 1 logical server on giip.
  * See [Logical Server Management](https://giipasp.azurewebsites.net/view/SMAHTML/LSvrList.asp)

## How to use

* You may add script on [script repository](https://giipasp.azurewebsites.net/view/SMAHTML/ScrRepo.asp)
  * Supported below language
    * xaml(Windows, reqire install UiPath or wwf(Windows Workflow foundation))
    * wsf(Windows Wscript)
    * vbs(Windows Visual basic)
    * bat(Windows batch file)
    * sh(Linux shell, bash)
    * pl(Perl, Windows/Linux, require installation)
    * rb(Ruby, Windows/Linux, require installation)
    * py(Python, Windows/Linux, require installation)
    * ahk(Auto Hot Key, Windows, require installation)
* After add a script, then click to move detail script page.

![Set Queue - Script Detail][giip-ssv2-ScrDetail-AddQueue]

[giip-ssv2-ScrDetail-AddQueue]: https://github.com/LowyShin/giip/blob/gh-pages/images/v2/ScrDetail-AddQueue.png "giip-ssv2-ScrDetail-AddQueue"


Have you been making backups to servers or placing scripts in servers and registering them to Cron to manage the servers?

How about managing all the scripts centrally and sending them to the server only when needed?

giip script merits are as below.

* Scripts reuse
* Able to check which scripts are running at a glance
* Reduce tasks when replacing servers
* Able to send commands to 100 servers right away
* Sending commands at a specific time that designated by schedule
* No need to check the time, which set up on server, every time
* Various type is available for scripts

Simple set up is needed to use scripts function. By spending around 1 minute, server management will be much easier.

[Make script for giip](Make-script-for-giip)
