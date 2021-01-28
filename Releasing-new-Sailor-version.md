# Prerequisites

Please refer to any document available on the Internet to generate gpg keys if you don't have any yet.
It is required to have valid keys to sign the archives.
Long story short, what you will need is to run something like:
````
gpg --full-gen-key
````

Before releasing a new Sailor version please make sure you have your `~/.gradle/gradle.properties` file. An example of this configuration file is shown below:

````
signing.keyId=SCD44FAB
signing.password=very_secret
signing.secretKeyRingFile=/Users/igor/.gnupg/secring.gpg
````
- signing.keyId - your key Id. You can find it with the command
````
~ gpg -K

sec   rsa4096 2021-01-25 [SC] [expires: 2023-01-25]
      52E8TE4E39A7362QQE17B708AD8E779ESCD44FAB
uid           [ultimate] Pavlo Voropaiev <mail@example.com>
ssb   rsa4096 2021-01-25 [E] [expires: 2023-01-25]
````
What you need is to copy the last 8 digits of the keyId (`SCD44FAB` in this case).
- signing.password - your passphrase
- signing.secretKeyRingFile - The absolute path to the secret key ring file containing your private key. Since gpg 2.1, you need to export the keys with command 
````
gpg --keyring secring.gpg --export-secret-keys > ~/.gnupg/secring.gpg
````

**Important NOTE:** You must send your keys to public servers in advance. Otherwise, you will get `Event: Failed: Signature Validation` after you upload archives to the staging repo. You can do it in this way:
````
gpg --export --armor SCD44FAB > fileName.pub
````
Then go to https://keys.openpgp.org/upload and upload the file there.


# RabbitMQ Server
The build process executes аn integration test among other tests. These integration tests require a RabbitMQ instance up and running. For that purpose please execute the `rabbitmq-server` command. The results should look like the following.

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

NOTE: If you push any changes to the Sailor GitHub repository with X.X.X-SNAPSHOT, circle.ci will automatically upload the SNAPSHOT version to Sonatype repository.

1. Bump sailor version to the target release, say our new release version is 3.0.0. Please change the version in the `build.gradle` as shown below (you must remove `-SNAPSHOT` from the version in order to push to the staging repo):

````
version = '3.0.0'
````

2. Now execute the following command to upload the archives. You can find the credentials in Bitwarden (`Sonatype elasticio AND JIRA`)

````
gradle clean build uploadArchives -PsonatypeUsername=YOUR_USERNAME -PsonatypePassword=YOUR_PASSWORD
.
.
.
.
BUILD SUCCESSFUL in 47s
13 actionable tasks: 13 executed
````

NOTE: In this step integration tests will be executed. You may have your tests failed with these logs:
````
java.lang.RuntimeException: java.security.InvalidKeyException: Illegal key size
	at io.elastic.sailor.impl.CryptoServiceImpl.encrypt(CryptoServiceImpl.java:85)
....
````
This can be easily fixed by replacing 2 JAR files in your JAVA security folder. See the steps to follow here: https://opensourceforgeeks.blogspot.com/2014/09/how-to-install-java-cryptography.html

3. Go to [Repository Manager](https://oss.sonatype.org/) and log in with your credentials (the same Sonatype credentials)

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


