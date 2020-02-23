__# Register first logical server

1. Add a new Customer
 * Click icon [CUSTOMER MANAGE] on top menu
 * ![Customer Manage](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-MainMenu-CustomerManage.png)
 * Click button [Add a Customer] on customer list page
 * ![Add a Customer](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Add%20a%20Customer.png)
 * input [Customer Code] you want (this code used at other information page)
 * ![Customer Code](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-ss-Customer%20Code.png)
 * input your customer's full name at [Customer Name] box
 * ![Customer Name](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Customer%20name.png)
 * Add a new Secret Key
 * Select customer you created at pull down menu on the screen of top area
 * ![Select Customer](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-TopBar-CustomerSelect.png)
 * Click icon [SECRETKEY] on top menu
 * ![SecretKey](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-MainMenu-SecretKeypng.png)
 * Click button [Add Service] on secret key list page
 * ![Add Service](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Add%20Service.png)
 * Input [Service Code] you want (this code used at other information page)
 * ![Service Code](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Service%20code%20.png)
 * Input full service name at [Service Name] box
 * ![Service Name](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Service%20Name.png)
 * Input service description at [Service Desc] box
 * ![Service Des](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Service%20Desc.png)
 * Click button [Insert record]
 * ![Insert record](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Insert%20record.png)
 * Click [SecretKey Add] on secretkey list page(If you does not create secret key, you cannot using automation on this service group)
* Add a new logical server
 * Click [Logical Server] on the top menu
 * ![Logical Server](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-MainMenu-LogicalServer.png)
 * Click button [Add Logical Server] on logical server list page
 * ![Add Logical Server](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Add%20Logical%20Server.png)
 * Input [Label] you want.(this label used for recognize logical server)
 * ![Label](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Label.png)
 * Select [Service Group] you created at SECRET KEY management page
 * ![Service Group](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Service%20Group.png)
 * Click the server label you created at logical server list page
 * Click button [giipAgentLinux02.sh]. (if you have windows, clicke [giipAgentWin.wsf])
 * ![giipAgentLinux02.s](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-giipAgentLinux02.sh.png)
 * Copy the script source text of inside box
 * ![inside box](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-inside%20box.png)
* Register script on managing server
 * connect the server for manage by SSH or etc.
 * Create a file [giipAgent.sh] using the vi command
 * Paste the source of copied by clipboard
 * Save and exit
* Register on crontab
  * `* * * * * bash --login -c 'sh /usr/local/scripts/giipAgent.sh'`
* Register the first your automation script
 * Click icon [Automation] on the top menu
 * ![Automation](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-MainMenu-Automation.png)
 * Click button [Script Management] on queue list page
 * ![Script Management](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Script%20Management.png)
 * Click button [Add a Script] on script list page
 * ![Add a Script](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Add%20a%20Script.png)
 * Input [Script Name] box
 * ![Script Name](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Script%20Name.png)
 * Select [Script type] menu
 * ![Script type](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Script%20type.png)
 * Input [Script Detail] box
 * ![Script Detail](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Script%20Detail.png)
 * Input [Script Source] box
 * ![Script Source](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Script%20Source.png)
 * Click button [Insert record]
 * ![Insert record](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Insert%20record.png)
* Apply your automation script to server
 * Click icon [Logical Server] on the top menu
 * ![Logical Server](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-MainMenu-LogicalServer.png)
 * Click server label you want
 * ![label](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Label.png)
 * Click button [Add Queue] on logical server detail page
 * ![Add Queue](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Add%20Queue.png)
 * Select menu [Script Name]
 *![Script Name](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-scriptname.png)
 * You may change [Interval]
 *![Interval](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Interval.png)
 * You may change reapeat
 * You may set start date. if blank, auto fill now.
 * You may change Status. default is active
 * You may put additional script for this server at [Custom variables]
 *![Custom variables](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-Custom%20variables.png)
 * Click button [Insert Queue]
 *![Insert Queue](https://github.com/LowyShin/giip/blob/gh-pages/images/ss/giip-SS-insertQue.png)

Well Done!! You may see working scripts. If does not work, check your server and script.

You can get giip recommend scripts as below.