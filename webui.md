# Intro

Build from the ground up to support easy deployment and management the OSv web interface is currently composed of three sections:

* Deploy, where we upload new zip files that contain our applications.
* Manage, where we start (and optionally stop) our applications.
* Monitor, where we can view JVM and OS metrics.

#### OSv home page:
![home page](https://github.com/cloudius-systems/mgmt/wiki/pics/osv-home.png)


## Deploy 

In this page we can select and upload zip files, each zip file should contain a json and the jar files of the application (see for full example), once a file has been uploaded it will turn up on the manage page.

#### Deploy page

![deploy page](https://github.com/cloudius-systems/mgmt/wiki/pics/osv-deploy.png)


#### Uploading main [example application](https://github.com/cloudius-systems/mgmt/tree/master/example)

![deployed](https://github.com/cloudius-systems/mgmt/wiki/pics/osv-deploy-uploaded.png)


## Manage 
In this section we can start and stop (see [Main Vs Runnable](https://github.com/cloudius-systems/mgmt/tree/master/example)) deployed applications.


#### Manage section empty
![manage](https://github.com/cloudius-systems/mgmt/wiki/pics/osv-manage-empty.png)

#### Manage main application
![manage-main](https://github.com/cloudius-systems/mgmt/wiki/pics/osv-manage-main.png)

Notice that when we run a main based application once we start it no further action could change its state:

#### Manage main running
![manage-main](https://github.com/cloudius-systems/mgmt/wiki/pics/osv-manage-main-running.png)


## Monitor 
In this section we can view (right now only permgen) different metrics of OSv

#### OSv monitor
![manage-main](https://github.com/cloudius-systems/mgmt/wiki/pics/osv-monitor.png)
