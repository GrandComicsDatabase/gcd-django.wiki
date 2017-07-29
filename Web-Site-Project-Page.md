GCD Web Site Project Master Page
--------------------------------

The GCD has recently moved to an entirely new server and code base! This page documents the ongoing work to implement more features and improve the new system, the initial deployment of which was somewhat rushed by the abrupt demise of our prior technical arrangement.

Our top priorities are:

-   Improving our ability to credit and document contributions
-   Improving the structure of our data for better display and search
-   Improving our user interface (\*we need a web designer for this\*)
-   Improving our search capabilities

We welcome assistance from programmers and non-programmers alike (yes, we have tasks for non-technical people!).

Development Environment
-----------------------

-   Mailing List: [gcd-tech at Google Groups](http://groups.google.com/group/gcd-tech)
-   Source Code: [gcd-django at github](https://github.com/GrandComicsDatabase/gcd-django)
-   Bug Tracking: [github issues](https://github.com/GrandComicsDatabase/gcd-django/issues)
-   Code Reviews: [github pull requests](https://github.com/GrandComicsDatabase/gcd-django/pulls) (please read the [Users' Guide](https://help.github.com/articles/about-pull-requests/))

Figuring out what all that stuff in GitHub actually is, and which parts we're really using:

-   [[Developer's Guide to the Code|Developer's-Guide-to-the-Code]]

How to set up a development environment:

Please use the [GCD Vagrant-based development environment](https://github.com/GrandComicsDatabase/gcd-django-vagrant-install)

Please join the mailing list and email us if you would like to help out!

3rd-party Documentation
-----------------------

-   [Python](http://www.python.org/doc)
-   [Django](http://docs.djangoproject.com/)
-   [MySQL](http://dev.mysql.com/doc/refman/5.0/en/)
-   [Elasticsearch](http://www.elasticsearch.org/guide/)
-   [Haystack](http://django-haystack.readthedocs.org/en/latest/)

Bug/Issue Tracking and Workflow Management
------------------------------------------

New issues should be filed and tracked in GitHub.

Issues are available for anyone to work on. If someone is assigned to an issue contact that person before on it.

Standards and Best Practices
----------------------------

Code submitted to the project should follow these standards. All changes go through code review and must be approved **before** being checked in. Some of these guidelines are covered in places such as the Django documentation, but the ones restated below are items we feel are important enough to be called out here.

### Using Pull Requests

See [pull requests on github](https://help.github.com/articles/about-pull-requests/)

### Standards For Python Code

Write Python 2.7 compatible code.  
This is our current production environment. Python 3 is not yet supported.

<!-- -->

Follow the [Python Style Guide](http://www.python.org/dev/peps/pep-0008/). Read the whole thing, as it is full of useful advice.  
This saves us from arguing over which of our personal styles should be used. Code that does not meet these guidelines will not be allowed through code review. If you find existing code that does not comply, please consider cleaning it up. Do not consider it an excuse to write more non-compliant code.

<!-- -->

Read [Python Idioms and Anti-Idioms](http://docs.python.org/howto/doanddont.html)  
And do what it says :-)

<!-- -->

Read the [Docstring Guide](http://www.python.org/dev/peps/pep-0257/)  
And do what it says :-)

<!-- -->

Always place one space after each comma separating function arguments.  
Unless of course there's a newline. For some reason this is not mentioned in the style guide, although all examples there follow it.

<!-- -->

When breaking a statement across two lines, if there is no obvious way to indent it, indent **two** characters **more** than the start of the statement.  
This makes it clear that the continued statement is not another indented block. When possible, line up continued statements by lining up arguments vertically, or the continued operand in an expression with the operand on the previous line. But when no such rule applies, use two extra spaces. Examples:

Breaking with an "obvious" indentations scheme of lining up operands vertically:

        foo = (bar.some_numeric_thingy +
               some_other_number)

Breaking when there is no obvious indentations scheme (so two spaces are used):

        SomeClass.some_list_of_things[indexy_bit].big_long_method_call(
          some_long_variable_name)
