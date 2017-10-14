# Unit Testing

Without a doubt, we discovered writing bash functions was simple - testing them for "the long haul" much more challenging.  Our "knee-jerk" reaction was to write "one off" tests - but that doesn't ensure our quality should we need to make changes.  With that said, we've provide a test harness vary similar in nature to [JUnit](http://junit.org) in what we call the [test-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/test-utils.sh) framework.  If you are familiar with [JUnit](http://junit.org) this should "hopefully" be obvious.  We do unit test (or try to) all our functions as can be found [here](https://github.com/FlossWare/scripts/tree/master/test/bash).

## How To

### Asserts
Asserts allow one to test certain conditions and fail if those conditions are not met (as in exit with a ```1``` as the status code).  Assert function names should resemble the intent.

#### Example

```bash
assert-equals "foo bar" "alpha beta"
assert-equals "theta force" "theta force"
assert-equals ${foo} ${bar}
```

#### assert-equals

This function accepts two parameters and ensures those parameters are equals.  

#### assert-not-equals


## Covered Code

The following unit tests have high test coverage:
* [common-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/common-utils.sh)
* [gitrepo-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/guthub-utils.sh)
* [git-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/git-utils.sh)
* [jenkins-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/jenkins-utils.sh)
* [json-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/json-utils.sh)
* [maven-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/maven-utils.sh)
* [rpm-utils.sh](https://github.com/FlossWare/scripts/blob/master/bash/rpm-utils.sh)
