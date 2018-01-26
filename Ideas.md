These are the really big high-level things we'd like to work on. Some are from a tech view, some from a comics database view. Many mundane tasks are found in our issue tracker.

### Search

We are currently using Elasticsearch and MySQL-database searches. General text searches with Elasticsearch work fine. But we need easy to use and better search for field-specific data, i.e. we need to replace our [Advanced Search](https://www.comics.org/search/advanced/).

### Improving and Extending the Database Structure

Due to our long history and our start as a database more than we have data not always stored as it should be under modern practices. E.g. we recently added creator records to our data, which we need to connect and use when entering credits. We have an experimental branch with ideas and concepts to improve our data representation and code structure. This needs to be evaluated and connected with the view-part of our codebase.

### REST API 

This will use [Django Rest Framework 2.x](http://django-rest-framework.org/) and start out with a basic read-only API for accessing the same public data that is provided in the SQL dumps.

### UI Revamp

The UI needs a revamp.  The my.comics.org project is already using [Bootstrap](http://twitter.github.com/bootstrap/) for the UI, and we are investigating doing the same with the main site.  Other front-end technologies may be endorsed as well as we flesh out this project.

### Code Upgrade

We are currently running Django 1.8 with Python 2.7. We need to update to Django 1.11 (at least) and Python 3.x.

### Comics Bibliography

We want to create a comics bibliography module within the database to fulfill one of our stated goals: "The ability to record references to all books and articles about comics stories, strips, and panels, their creators, their publishers, or profiles or histories of comics features, characters, or publications." 

The features and design of this module are under discussion by the [Comics Bibliography Committee](http://docs.comics.org/wiki/Committees#Comics_Bibliography_Committee), whose [draft report](https://docs.google.com/document/d/1FAv9LsCKLoRWUN31hQgTv0u7io6mVaw3wjrhO2_n4H4/edit?usp=sharing) may provide further details.

### Comic Strips

We would like to build a newspaper comic strip database.

Any and all strips and cartoons from any and all local or national newspapers, including college/university newspapers and alternative newspapers, from any country, are eligible for inclusion. See the [Comic Strip Committee report](http://docs.comics.org/wiki/Report_-_Comic_Strip_Committee) for more details.

### New Error Tracker

We have a Bugzilla-based submission-system for errors in our database. We want to integrate that into our Django setup (using the same login) by using a suitable Django package adapted to our needs. By that, we can  connect error submissions to the particular field in question, or the submitted error can appear directly as a comment in the issue in question. Further functionalities using a Django-based error tracker would need to be discussed.

### Character Database

Create a database of Characters, similar to the Creator records database. A report is in the discussing stage.
