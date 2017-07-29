## Where to find us

Planning, discussion and review of technical work for the Grand Comics Database primarily takes place on the [gcd-tech](https://groups.google.com/forum/?fromgroups#!forum/gcd-tech) mailing list.

## Technical Details
+ [[Technical Volunteer Requirements|Technical Volunteer Requirements]] (learn what's involved in doing tech work for the GCD!)  
+ [[Web Site Project Page|Web Site Project Page]] 
+ [[Developer's-Guide-to-the-Code]]
+ [GCD Vagrant-based development environment](https://github.com/GrandComicsDatabase/gcd-django-vagrant-install)

## Large Project List

These are the really big things we'd like to work on in the next few years.  Some are already underway.  Others may not start for a year or more.

### REST API with DRF

This will use [Django Rest Framework 2.x](http://django-rest-framework.org/) and start out with a basic read-only API for accessing the same public data that is provided in the SQL dumps.

### `my.comics.org`

This is an additional site that will sit on top of the GCD proper and allow users to store information about their own collections.

### UI Revamp with Bootstrap

The UI needs a revamp.  The my.comics.org project is already planning to use [Bootstrap](http://twitter.github.com/bootstrap/) for the UI, and we would like to do the same with the main site.  Other front-end technologies may be endorsed as well as we flesh out this project.

### Who's Who implementation and integration

The GCD is the custodian of [Jerry Bails' Who's Who](http://bailsprojects.com/whoswho.aspx) with a mandate to integrate it with the current GCD and support updates to the Who's Who data.  A working committee set up by the GCD Board has produced a set of requirements for this work which will be linked to this wiki at some point.
