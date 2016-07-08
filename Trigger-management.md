* Click icon [Logical Server]
* Click label from logical server list page
* Click [Trigger Add] button in logical server detail page
* You may change server or trigger value

![alt text][Trigger Management]

* Key
 * Pull down menu
   * "lssn" (fixed)
   * Logical Server
 * Pull down menu
   * You may select logical Server, then change logical server data
* Factor
 * Pull down menu
   * factor of KVS API
   * You may use for making category
 * [Filter] button
   * If you click button, show data of filtered by factor
* Trigger
 * Input box
   * Attribute
   * You may copy and paste field name from JSON data as below of data page
   * If you input 'giipLogDate' then you can check logging time
 * Pull down menu
   * You may select logic
 * Input box
   * You may input value for logic
 * [Filter] Button
   * If you click after fill above, Change to yellow color the lists.
* Action (Under construct)
 * pull down menu
   * You may select your own script
   * Script execute when triggered status.
* Mail
 * input box
   * If you fill your email address and check the check box, You can receive triggered status.
   * If you send sevral users, you need to make one mailing list and fill it.
 * Check box
   * Activate mail notification
* SMS (Activate when you contact to me)
 * Input box 
   * You may input Phone number
 * Check box
   * Activate SMS notification
* [Add Trigger] button
  * If you click this button, save trigger configuration
  * You may save same trigger configuration
  * You may save trigger configuration fit to your situation

You can see triggered data as graph, when you added trigger point
![alt text][Trigger Management]

X : Checked date
Y : Attribute you select

[Trigger Management]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-TriggerAdd01.png "giip Trigger Management"

[Trigger Graph]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-TriggerAdd01-Graph.png "giip Trigger Graph"

