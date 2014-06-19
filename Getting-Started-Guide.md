* [Prerequisite Software](#prereq)
* [Installation and Configuration](#install)
  * [Build SpringTrader](#build-application)
  * [Create Service Instances](#create-service-instances)
  * [Push Application Components](#push-applications)
* [Run SpringTrader](#run)
* [Deploy from STS](#sts)

<a name="prereq"/>
# Prerequisite Software
The following software is required to build, deploy and run the SpringTrader application.
### To Build
* Git 1.7.10 or later
* Java 1.6 - note that currently the tests are not passing with Java 1.7, though with a `.\gradlew build release -x test` the war files are generated and the application does run.

### To deploy
* A Cloud Foundry PaaS ([run.pivotal.io](http://run.pivotal.io) works beautifully)
* [Cloud Foundry CLI](http://docs.cloudfoundry.org/devguide/installcf/)

### Optional Software
* vFabric RabbitMQ Management Plug-in (to view channel/queue stats)
* MySQL client (to view database records)

<a name="install"/>
<a name="build-application">

## Build Application

#### Clone springtrader repo

Clone SpringTrader github repo under your home directory. It should create the ~/springtrader-cf folder.
```
git clone git@github.com:cf-platform-eng/springtrader-cf.git
```
Note: Please see github help for generating ssh keys: https://help.github.com/articles/generating-ssh-keys

As an alternative you can use the https method: https://github.com/cf-platform-eng/springtrader-cf.git

### Build springtrader
First you need to set some environment variables for Gradle:

```
export GRADLE_OPTS='-Xmx1024m -Xms256m -XX:MaxPermSize=512m'
```
If you are behind proxy, add proxy to GRADLE_OPTS 
```
export GRADLE_OPTS=$GRADLE_OPTS" -Dhttp.proxyHost=http://proxy.vmware.com -Dhttp.proxyPort=3128"
```

Run gradle build
```
cd ~/springtrader-cf
./gradlew clean build release
```
Note that if you have Java 1.7 installed there are some tests that will fail, though the application will otherwise successfully build and run with Java 1.7. To compile without the tests you can execute the following command:
```
cd ~/springtrader-cf
./gradlew clean build release -x test
```

This should generate following files under dist folder
```
ls dist
spring-nanotrader-asynch-services-1.0.1.BUILD-SNAPSHOT.war
spring-nanotrader-services-1.0.1.BUILD-SNAPSHOT.war
spring-nanotrader-web-1.0.1.BUILD-SNAPSHOT.war
spring-nanotrader-web-1.0.1.BUILD-SNAPSHOT.tgz
DataGenerator.zip
```


<a name="create-service-instances">
## Create Service Instances

```
cf create-service cleardb spark tradersql
cf create-service cloudamqp lemur tradermessaging
```
<a name="push-applications">
## Push Application Components

### Edit Deployment Script

An earlier instantiation of this project used a manifest to deploy the application and the first step was to make some minor edits to that manifest before pushing the app. In this version the manifest is no longer used. This is due to the fact that we are deploying an application to Cloud Foundry that is then also used as a service, via user provided service instance, with another pushed application binding to it. The manifest does not support the creation of user provided service instances so (begrudginly) we've had to move over to this imperative script.

The script is structured as follows: The first few lines assign names to the three application instances that will be pushed. Also assigned is the domain to which the apps will be pushed, as well as the names of existing service instances - one mysql database and one rabbitmq instance. These are the names you will need to change; I already own the routes traderweb.cfapps.io, traderfront.cfapps.io and traderback.cfapps.io, so if you try to deploy to run.pivotal.io without editing this script it will fail. Two more notes: 1) you should not have to change anything other than the names at the top of the script and 2) we are still assuming you created the service instances before running this script.

Your deployment script might look like this after edit:

```
#!/bin/sh

frontName=myveryowntraderfront
webName=myveryowntraderweb
backName=myveryowntraderback
domain=cfapps.io
sqlName=stsql
messagingName=stmessaging

date

echo Deploying front end services tier
gcf push -p dist/spring-nanotrader-services-1.0.1.BUILD-SNAPSHOT.war -m 1G -t 180 -d $domain -n $frontName --no-start $frontName
gcf bind-service $frontName $sqlName
gcf bind-service $frontName $messagingName
gcf push -p dist/spring-nanotrader-services-1.0.1.BUILD-SNAPSHOT.war -m 1G -t 180 -d $domain -n $frontName $frontName

echo Making this app available as a service instance
gcf cups $frontName -p '{"uri":"http://'$frontName'.'$domain'/api/"}'

echo Deploying the web tier
gcf push -p dist/spring-nanotrader-web-1.0.1.BUILD-SNAPSHOT.war -m 1G -t 180 -d $domain -n $webName --no-start $webName
gcf bind-service $webName $frontName
gcf push -p dist/spring-nanotrader-web-1.0.1.BUILD-SNAPSHOT.war -m 1G -t 180 -d $domain -n $webName $webName

echo Deploying back end services tier
gcf push -p dist/spring-nanotrader-asynch-services-1.0.1.BUILD-SNAPSHOT.war -m 1G -t 180 -d $domain -n $backName --no-start $backName
gcf bind-service $backName $sqlName
gcf bind-service $backName $messagingName
gcf push -p dist/spring-nanotrader-asynch-services-1.0.1.BUILD-SNAPSHOT.war -m 1G -t 180 -d $domain -n $backName $backName

date
```

### Deploy the Application
After saving the deployment script you can simply push the entire application (the three war files), with service bindings, by issuing the following command:

```
./deployApp.sh
```
	
<a name="run">
## Run SpringTrader Application

This is already done - your application is running at the URL reported in the output of the push command.  Look for the URL of the traderfront application and try that in your browser.

### Ticker Data (auto loaded)

The current application configuration includes the [loading of quote data](https://github.com/cf-platform-eng/springtrader-cf/blob/master/spring-nanotrader-data/src/main/resources/META-INF/spring/applicationContext.xml#L97) - that is, a set of tickers and prices associated. If this loads correctly on startup and you access the application you should see something like this:

![Spring Trader Startscreen](https://raw.github.com/cf-platform-eng/springtrader-cf/master/wiki/springtrader-startscreen.png)

If the ticker data is not shown across the top and you see only the username and password fields then the quote data was likely not loaded; you can use whatever MySQL client you'd like to have a look into the database. You will probably have the tables but the quote table is likely empty.  To troubleshoot this:

In ...spring-nanotrader-services/src/main/resources/log4j.xml change these lines:
```
<logger name="org.hibernate">
   <level value="error" />
</logger>
```
to these:
```
<logger name="org.hibernate">
   <level value="debug" />
</logger>
```

Start streaming logs for your app with

```
cf logs <traderfrontappname>
```
and re-push the app. Inspect the logs.

### Generate Sample Data
After the "springtrader" tc Server instance is running, you can optionally load sample data into the database.

... coming soon.
