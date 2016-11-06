Server info
-----------------------------------------------------
* Description:	Ubuntu 14.04.5 LTS
* Hosting provider: Amazon web services

Elastic Search info
-----------------------------------------------------
* Location: http://35.162.68.100:9200/
* Name: a2bNode
* Cluster name: a2bCluster
* Version: 1.7.2

DM @brianofrim if you want the ssh creds. Can't post them here b/c  http://www.theregister.co.uk/2015/01/06/dev_blunder_shows_github_crawling_with_keyslurping_bots/

What to do if elastic search stops working?
----------------------------------------------------
```
sudo service elasticsearch restart
```
OR
```
sudo service elasticsearch start
```

Then check if its running with 
```
sudo service elasticsearch status
```
