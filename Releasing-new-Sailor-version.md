# Prerequisites

Before releasing a new Sailor version please make sure you have your `~/.gradle/gradle.properties` file. An example of this configuration file is shown below:

````
signing.keyId=A119E73C
signing.password=very_secret
signing.secretKeyRingFile=/Users/igor/.gnupg/secring.gpg
````

The build process executes among integration test among other tests. These integration tests require a RabbitMQ instance up and running. For that purpose please execute the `rabbitmq-server` command. The results should look like the following.

````
  ~ rabbitmq-server 

  ##  ##      RabbitMQ 3.8.3
  ##  ##
  ##########  Copyright (c) 2007-2020 Pivotal Software, Inc.
  ######  ##
  ##########  Licensed under the MPL 1.1. Website: https://rabbitmq.com

  Doc guides: https://rabbitmq.com/documentation.html
  Support:    https://rabbitmq.com/contact.html
  Tutorials:  https://rabbitmq.com/getstarted.html
  Monitoring: https://rabbitmq.com/monitoring.html

  Logs: /usr/local/var/log/rabbitmq/rabbit@localhost.log
        /usr/local/var/log/rabbitmq/rabbit@localhost_upgrade.log

  Config file(s): (none)

  Starting broker... completed with 6 plugins.
````
Now you are ready to release Sailor.

# Release process

Now go to your local copy of the Sailor code and perform the following steps

1. Bump sailor version to the target release, say our new release version is 3.0.0. Please change the version in the `build.gradle` as shown below:

````
version = '3.0.0'
````

2. Now execute the following command to upload the archives

````
gradle clean build uploadArchives -PsonatypeUsername=YOUR_USERNAME -PsonatypePassword=YOUR_PASSWORD
.
.
.
.
BUILD SUCCESSFUL in 47s
13 actionable tasks: 13 executed
````

3. Go to [Repository Manager](https://oss.sonatype.org/) and login with your credentials

4. Under `Staging Repositories` you will find a freshly created repo for elastic.io

<img width="717" alt="Nexus Repository Manager 2021-01-28 13-48-33" src="https://user-images.githubusercontent.com/464220/106140893-a906ee80-616f-11eb-920f-ff142b728d66.png">

5. Close the repository

Select the repository and click on the `Close` button. A popup confirmation will appear and ask you for a description. Type something like "Releasing version 3.0.0" and hit the button.

<img width="403" alt="Nexus Repository Manager 2021-01-28 13-52-17" src="https://user-images.githubusercontent.com/464220/106141193-1024a300-6170-11eb-9aab-5c2bd5169596.png">

6. Wait until the repo is closed

You can check the process in the `Activity` tab. Use the `Refresh` button to get the update of the latest status. Once the repository is finally closed, the `Release` button is enabled.

<img width="488" alt="Nexus Repository Manager 2021-01-28 13-56-29" src="https://user-images.githubusercontent.com/464220/106141617-a8228c80-6170-11eb-8948-ddd34c53c58b.png">

7. Use the staging repo for testing

In the `Summary` tab you can find the URL of the repo. Use this url in your components to test the Sailor version before it is finally released and published to Maven central

<img width="291" alt="Nexus Repository Manager 2021-01-28 13-58-47" src="https://user-images.githubusercontent.com/464220/106141802-f899ea00-6170-11eb-90dd-206522290830.png">

8. Release it

Once you finally decided that you want to publish the Sailor artefacts to Maven Central, hit the `Release` button, provide the description in the confirmation popup, confirm and wait for the process to complete. Once the artefacts were successfully published to Maven Central, your staging repository will be deleted.

9. Use the artefacts from Maven Central

Usually it takes 8 to 24 hour for the published artefacts to appear on Maven Central. Just check [here](https://search.maven.org/search?q=a:sailor-jvm) to find out if the Sailor version is finally publicly available.

10. Bump the new SNAPSHOT version

Now go to your `build.gradle` file and bump the version again. But this time it should be a SNAPSHOT version. For example `3.0.1-SNAPSHOT`. Commit your changes back to GitHub and merge into `master` branch.


