# Bintray

We've included a number of scripts to create, list and delete artifacts using the [Bintray API] (https://bintray.com/docs/api).  While not all command line parameters are used by each script, the following bulleted list denotes the recognized options (some familiarity with [Bintray] (https://bintray.com) may provide better clarity):
* `--bintrayUser` - your user name.
* `--bintrayKey` - your API key.
* `--bintrayAccount` - your account name (really your organization name).
* `--bintrayRepo` - the repo type like maven, rpm, etc.
* `--bintrayLicenses` - for now, a single entry license name you use when creating a package.  For example GPL-3.0.
* `--bintrayPackage` - the package name.
* `--bintrayDescription` - a description like a package description.
* `--bintrayVersion` - a version of an artifact.
* `--bintrayFile` - the actual local artifact you will publish.
* `--bintrayContext` - this is a [FlossWare Scripts] (https://github.com/FlossWare/scripts) specific item and it denotes the context in which you are working.  For example, if you are publishing RPMs, its the spec file used to build the RPM or a `pom.xml`.