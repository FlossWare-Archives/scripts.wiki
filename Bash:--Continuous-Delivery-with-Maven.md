# Maven

## Pre Build

For a `pom.xml`, versioning increments the third digit of an assumed three digit versioning scheme as denoted in the `version` element (namely incrementing `Release`):  `Major.Minor.Release`.  As an exmaple:

```xml
  <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<groupId>org.flossware</groupId>
	<artifactId>scripts-test-maven</artifactId>
	<version>1.0.3</version>
```

The next version will be `1.0.4` as seen below:

```xml
  <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<groupId>org.flossware</groupId>
	<artifactId>scripts-test-maven</artifactId>
	<version>1.0.4</version>
```

Add an "Execute Shell" command before any [Maven] (http://maven.apache.org) invocation line as follows:

```bash
cd $WORKSPACE &&
$WORKSPACE/../FlossWare-scripts/bash/continuous-delivery/prepare-maven-git-release.sh
```

## Post Build

After your [Maven] (http://maven.apache.org) invocation line (something akin to "Invoke top-level Maven targets" within the "Build" section of your job), you will want to have an "Execute Shell" command like:

```bash
cd $WORKSPACE &&
$WORKSPACE/../FlossWare-scripts/bash/openshift/openshift-push-to-gitrepo.sh
```

Should you use an artifact hosting service such as [Bintray] (https://bintray.com), you will want to do something similar to the following:

```bash
cd $WORKSPACE &&
$WORKSPACE/../FlossWare-scripts/bash/openshift/openshift-push-to-gitrepo.sh &&
$WORKSPACE/../FlossWare-scripts/bash/bintray/maven-publish.sh --bintrayUser someUser --bintrayKey abcdefghijklmnopqrstuvwxyz0123456789ABCD --bintrayAccount someAccount --bintrayPackage somePackage
```

The line `$WORKSPACE/../FlossWare-scripts/bash/openshift/openshift-push-to-gitrepo.sh` will commit and tag your `pom.xml` and push it out to either [GitHub] (https://github.com/) or [Bitbucket] (https://bitbucket.org/).

Please note, supply the appropriate values to the `maven-publish.sh` script based upon your account - see the Bintray section below for more information.
