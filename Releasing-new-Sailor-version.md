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

## Testing Sailor (SNAPSHOT)
Prior to releasing you want to test the Sailor first. Historically, we used to publish Sailor snapshot versions to Maven Central. At some point they have stopped providing such feature. Instead, we introduced a Gradle build script that creates a fat JAR file (an archive containing the Sailor itself along with all the sub-dependencies). This file will be created and stored as a CircleCi artifact for 30 days.
To download the file push Sailor code to the GitHub branch with the -SNAPSHOT version and wait until all the CircleCi build jobs finish (incl. dependencies audit, tests and test_and_build_snapshot). Once all is done, go to the `test_and_build_snapshot` build on CircleCi and navigate to the `Artifacts` tab and find the file there - e.g. `sailor-jvm-4.0.3-SNAPSHOT.jar`

<img width="1167" alt="image" src="https://github.com/user-attachments/assets/586faaef-ee2e-451a-a6d6-0737f9b6db9d">

Copy this file to the component you want to test with the latest snapshot version into the `lib` folder (create it in the component's root if it does not exist) and let the Gradle know Sailor is located in the filesystem instead of looking it up in Maven Central. For it go to the `build.gradle` file in the component root and in the `dependencies` section comment or temporarily remove the current Sailor line. It looks like the following:
````
compile 'io.elastic:sailor-jvm:4.0.3' // For older Gradle versions (E.g. 5.4.1)
````
or
````
implementation 'io.elastic:sailor-jvm:4.0.3' // For newer Gradle versions (e.g. 7.5.1)
````
and add the line into that section:
````
compile files("./lib/sailor-jvm-4.0.3-SNAPSHOT.jar") // For older Gradle versions (E.g. 5.4.1)
````
or
````
implementation files("./lib/sailor-jvm-4.0.3-SNAPSHOT.jar") // For newer Gradle versions (e.g. 7.5.1)
````

This is it to be able to push a component to the platform and test it with the snapshot version.

# Releasing a New Sailor Version

This document outlines the process for releasing new versions of the Sailor JVM library.

## Prerequisites

Before you can release a new version, you need to have the following set up:

### 1. GPG Key

You need a GPG key to sign the artifacts. If you don't have one, you can generate one using the following command:

```bash
gpg --full-generate-key
```

Follow the prompts to create your key. Once you have a key, you need to publish it to a public key server:

```bash
gpg --keyserver keys.openpgp.org --send-keys YOUR_KEY_ID
```

Replace `YOUR_KEY_ID` with the ID of your GPG key.

### 2. PGP Signing Credentials in `~/.gradle/gradle.properties`

You need to configure your Gradle properties with your GPG signing credentials. Create or edit the `~/.gradle/gradle.properties` file in your home directory and add the following:

```properties
# PGP Signing Credentials
signingPassword=YOUR_PGP_PASSPHRASE
signingKeyBase64=YOUR_BASE64_ENCODED_PGP_PRIVATE_KEY
```

*   `signingPassword`: The passphrase for your GPG key.
*   `signingKeyBase64`: Your base64 encoded PGP private key. You can get this by running: `gpg --export-secret-keys --armor YOUR_KEY_ID | base64`

## Releasing a New Version

The release process involves two main steps: updating the version and creating the release bundle.

### Step 1: Update the Version

In the `build.gradle` file, update the `version` property to the new release version. For example:

```groovy
version = '5.0.1'
```

Make sure to remove the `-SNAPSHOT` suffix.

### Step 2: Create the Release Bundle

Run the following command to create the release bundle:

```bash
./gradlew clean build
```

This will generate a zip file at `build/bundle/sailor-jvm-bundle-X.X.X.zip` (where `X.X.X` is the version). This bundle contains all the necessary artifacts, signatures, and checksums for publishing to Maven Central.

### Step 3: Upload to Maven Central Repository

1.  Log in to the [Maven Central Repository](https://central.sonatype.com/publishing) with the [Sonatype elasticio AND JIRA](https://vault.bitwarden.com/#/vault?search=sona&itemId=4ee51ae1-dffb-43ce-99f1-acb10094d3b0&action=view) Credentials in Bitwarden.
2.  Click the **Publish Component** button and choose the `sailor-jvm-bundle-X.X.X.zip` file from your `build/bundle` directory.
3.  Click **Upload Bundle**.

### Step 4: Release from Sonatype

After the upload is complete, you need to publish the bundle:

1.  On the same page click on **Publish**.
2.  Wait...

Your new version will now be published to Maven Central. This can take some time to appear in the public search.

## Bumping the Next Snapshot Version

After a successful release, you should update the `version` in `build.gradle` to the next snapshot version. For example:

```groovy
version = '5.0.2-SNAPSHOT'
```

Commit and push this change to the `master` branch.
