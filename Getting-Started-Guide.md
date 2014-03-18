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

### Edit Manifest File

At the moment only two of the generated war files will be pushed to Cloud Foundry, the spring-nanotrader-services* and the spring-nanotrader-asynch-services* (see the Known Limitations of the main repository README for an explanation).  You could, of course push these individually, however, we have provided a manifest file that allows for both to be pushed with a single command. The manifest file as we have provided it, however, is not quite valid; we have put two placeholders in which you much fill before pushing the application.

Edit the manfiest, replacing the {name for your ...} (get rid of the {}). If you are deploying to run.pivotal.io you should make sure that you choose a name that others are not likely to have used as this will bind the application to a route with the common host of cfapps.io (the default host for applications deployed to run.pivotal.io); for example, your manifest might look like this after edit:

```
---
timeout: 180
memory: 1G
domain: cfapps.io
instances: 1
services:
- tradersql
- tradermessaging
applications:
- name: traderback
  path: dist/spring-nanotrader-asynch-services-1.0.1.BUILD-SNAPSHOT.war
  host: cdavisafctraderback
- name: traderfront
  path: dist/spring-nanotrader-services-1.0.1.BUILD-SNAPSHOT.war
  host: cdavisafctraderfront
```

### Deploy the Application
After saving the manifest file you can simply push the entire application (the two war files), with service bindings, by issuing the following command:

```
cf push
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
