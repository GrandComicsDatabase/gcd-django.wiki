## Where to find us

Planning, discussion and review of technical work for the Grand Comics Database primarily takes place on the [gcd-tech](https://groups.google.com/forum/?fromgroups#!forum/gcd-tech) mailing list.

## Technical Details
+ [[Technical Volunteer Requirements]] (learn what's involved in doing tech work for the GCD!)  
+ [[Web Site Project Page]] 
+ Software
  + [[Developer's-Guide-to-the-Code]]
  * [[Development-Environment]]
+ Database
  + the django-models are the ground truth of the database schema, the following graph shows the core database objects (Feb 2024)  
Core Schema:
![ERD Schema](https://docs.comics.org/images/8/89/GCDSchema_Graph.png)
Full Schema:
![ERD Schema](https://docs.comics.org/images/0/0e/GCDFullSchema_graph.png)
  + [Old Schema Description](https://docs.comics.org/wiki/Current_Schema) (from Feb 2010, still the best description we have)
  + [Old New Schema Description](https://docs.comics.org/wiki/New_Fun_Schema) (intended New Schema from 2010)
## Large Project List

These are the really big things we'd like to work on in the next few years.  Some are already underway.  Others may not start for a year or more.

### REST API with DRF

This will use [Django Rest Framework 2.x](http://django-rest-framework.org/) and start out with a basic read-only API for accessing the same public data that is provided in the SQL dumps.

### UI Revamp

The UI needs a revamp.  The my.comics.org project is already using [Bootstrap](http://twitter.github.com/bootstrap/) for the UI, and we are investigating to do the same with the main site.  Other front-end technologies may be endorsed as well as we flesh out this project.
