**_Under Construction_**
# Establishing a local Development Environment

## Development Options
There are multiple ways that you can establish your local GCD development environment.  Refer to the specific instructions below:
1. [Virtualenv](https://github.com/GrandComicsDatabase/gcd-django/wiki/Virtualenv-Development-Env) - These instructions were updated and validated in September, 2023.
1. [Docker](https://github.com/GrandComicsDatabase/gcd-django-docker) - _These instructions should work and were last validated on ???_
1. [Vagrant](https://github.com/GrandComicsDatabase/gcd-django-vagrant-install) - _These instructions have not been maintained and it will require some effort to get this working again.  The recommendation is to use one of the other options.  However if you do get this to work please let everyone know on the [gcd-tech](https://groups.google.com/g/gcd-tech) and update the instructions._ 


## Limitations of the Local Development Environment

The follow capabilities are either challenging to test in your local development environment or not possible due to data restrictions.  Testing for changes in these areas should be discussed on the [gcd-tech](https://groups.google.com/g/gcd-tech) group to be tested on the BETA site.

* Existing covers are not available via the data dump and can not be accessed in your local environment.  
* Adding new users