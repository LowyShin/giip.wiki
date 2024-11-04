## system information API

* Base URL : https://giipasp.azurewebsites.net
  * If you does not use api domain, it return no response.

## Authentication

* giip API works no ID / PW authentication.
* You may call API with Secret Key and resource code.
  * See [Secret Key](https://github.com/LowyShin/giip/wiki/Quick-Start-Manual#5-add-secret-key).
* When you feel Secret Key was known to others, You may change on the web console and block all automation works using old secret key.

## Basic System API
* [[getServerList]] : You can get logical server list.
* [[SysInfoUpdate]] : You can get logical server detail information.
* [[AddLogicalMachine]] : Add logical machine.

## Project API
* [[getProjectDetailByAT]] : You can get project detail information.
* [[getProjectListByAT]] : You can get project list information.
* [[createProjectByAT]] : You can create new project.
* [[deleteProjectByAT]] : You can delete created project.

## Server API
* [[getServerDetailByAT]] : You can get server detail information.
* [[getServerList]] : You can get server list information.
* [[getServerCustomList]] : You can get server list information.
* [[createServerByAT]] : You can create new server.
* [[updateServerByAT]] : You can update created server.
* [[deleteServerByAT]] : You can delete created server.

## Service API
* [[getServiceDetailByAT]] : You can get service detail information.
* [[getServiceListByAT]] : You can get service list information.
* [[createServiceByAT]] : You can create new service.
* [[deleteServiceByAT]] : You can delete created service.

## Script API
* [[getScriptDetailByAT]] : You can get script detail information.
* [[getScriptList]] : You can get script list information.
* [[createScriptByAT]] : You can create new script.
* [[updateScriptByAT]] : You can update created script.
* [[deleteScriptByAT]] : You can delete created script.

## Queue API
* [[getQueueItem]] : You can get queue detail information.
* [[getQueueList]] : You can get queue list information.

## CQE (Command Queue Engine)
* [[Queue List]] : You can get queue list of logical machine.
* [[Add Queue to Machine]] : Add queue to logical machine.
* [[Enforce Queue]] : You can push your queue to logical machine immediately.

## KVS API
* [[KVS put API]]
* [[KVS flot API]]
 * You can put any system information and trigger and get message or do server action using KVS API
 * more example : [examples](/LowyShin/giip/tree/gh-pages/giipscripts)
* [getKVSAttrib](getKVStoJSON) : Get attribute value you triggered.
* [[getKVSFactorLast]] : Get last factor data.
* [[getKVSFactorRange]] : Get KVS factor data by range.
* [[getKVSFactorGroup]] : Get KVS factor group data.

## JSON to Graph
* You can make viewer standard JSON graph(morris, jplot, etc) using giip KVS API
![alt text][giip-SS-morrisGraph]

## JSON to Table
* You can make your own html table using giip KVS API
* Verb : [[getKVSFactorLast]]
![alt text][giip-SS-JSONTable]

## Messaging API
* 1607 Lowy, Moving and integrate to KVS API.
* You can use When you using now, But this function will be disappeared.
* You can get any type of message using message API

[giip-SS-morrisGraph]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-morrisGraph.png "giip morris graph"
[giip-SS-JSONTable]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-JSONTable.png "giip JSON table"
