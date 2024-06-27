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

In order to release the production-grade Sailor:

1. Bump Sailor version to the target release, say our new release version is 4.0.2. Please change the version in the `build.gradle` as shown below (you must remove `-SNAPSHOT` from the version in order to push to the staging repo):

````
version = '4.0.2'
````

2. Now execute the following command to build the bundle file:

````
./gradlew clean publishToMavenLocal
.
.
.
.
BUILD SUCCESSFUL in 47s
14 actionable tasks: 14 executed
````

NOTE: In this step integration tests will be executed. You may have your tests failed with these logs:
````
java.lang.RuntimeException: java.security.InvalidKeyException: Illegal key size
	at io.elastic.sailor.impl.CryptoServiceImpl.encrypt(CryptoServiceImpl.java:85)
....
````
This can be easily fixed by replacing 2 JAR files in your JAVA security folder. See the steps to follow here: https://opensourceforgeeks.blogspot.com/2014/09/how-to-install-java-cryptography.html

3. Go to [Repository Manager](https://oss.sonatype.org/) and log in with your credentials (You can find the credentials in Bitwarden (`Sonatype elasticio AND JIRA`))

4. Under `Staging Upload` Select Upload Mode: Artifact Bundle.

<img width="1002" alt="image" src="https://github.com/elasticio/sailor-jvm/assets/8449044/96b81377-a24a-4c18-b411-e9ea3efaaa49">

And select your 'bundle.jar' file form the './build/sailorReleaseBundle' folder and click 'Upload Bundle'.

5. Now you can go to the 'Staging repositories' and see that the repository is already closed (it is done automatically for all uploaded bundles)

7. Use the staging repo for testing

In the `Summary` tab you can find the URL of the repo. Use this url in your components to test the Sailor version before it is finally released and published to Maven central

<img width="291" alt="Nexus Repository Manager 2021-01-28 13-58-47" src="https://user-images.githubusercontent.com/464220/106141802-f899ea00-6170-11eb-90dd-206522290830.png">

8. Release it

Once you finally decided that you want to publish the Sailor artefacts to Maven Central, hit the `Release` button, provide the description in the confirmation popup, confirm and wait for the process to complete. Once the artefacts were successfully published to Maven Central, your staging repository will be deleted.

9. Use the artefacts from Maven Central

Usually it takes 8 to 24 hour for the published artefacts to appear on Maven Central. Just check [here](https://search.maven.org/search?q=a:sailor-jvm) to find out if the Sailor version is finally publicly available.

10. Bump the new SNAPSHOT version

Now go to your `build.gradle` file and bump the version again. But this time it should be a SNAPSHOT version. For example `3.0.1-SNAPSHOT`. Commit your changes back to GitHub and merge into `master` branch.


