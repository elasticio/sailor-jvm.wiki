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

