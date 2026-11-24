## GCD Web Site Project Master Page

This page documents the ongoing work to implement more features and
improve the new system.

Our top priorities are:

-   Improving our user interface (\*we need a web designer for this\*)
-   Improving our search capabilities
-   Improving the structure of our data for better display and search
-   Extending the capabilities of the database 

We welcome assistance from programmers and non-programmers alike (yes, we have tasks for non-technical people\!).

## Development Environment

  - Mailing List: [gcd-tech at Google Groups](http://groups.google.com/group/gcd-tech)
  - Source Code: [gcd-django at github](https://github.com/GrandComicsDatabase/gcd-django)
  - Bug Tracking: GitHub Issues (https://github.com/GrandComicsDatabase/gcd-django/issues)
  - Code Reviews: [github pull requests](https://github.com/GrandComicsDatabase/gcd-django/pulls) (please read the [Users' Guide](https://help.github.com/articles/about-pull-requests/))

Figuring out what all that stuff in GitHub actually is, and which parts we're really using:

  - [[Developer's Guide to the Code]]

How to set up a development environment:

For local setup, start with
[Development Environment](https://github.com/GrandComicsDatabase/gcd-django/wiki/Development-Environment).
It links to the current Docker, native macOS, Ubuntu, WSL2 and local
Dev Container guides maintained in the main repository.

Please join the mailing list and email us if you would like to help
out\!

## 3rd-party Documentation

  - [Python](http://www.python.org/doc)
  - [Django](http://docs.djangoproject.com/)
  - [MySQL](http://dev.mysql.com/doc/refman/5.0/en/)
  - [Elasticsearch](http://www.elasticsearch.org/guide/)
  - [Haystack](http://django-haystack.readthedocs.org/en/latest/)

## Bug/Issue Tracking and Workflow Management

New issues should be filed and tracked in our [issue tracker](https://github.com/GrandComicsDatabase/gcd-django/issues).

Issues are available for anyone to work on. If someone is assigned to an issue contact that person before on it.

## Standards and Best Practices

Code submitted to the project should follow these standards. All changes go through code review and must be approved **before** being checked in. Some of these guidelines are covered in places such as the Django
documentation, but the ones restated below are items we feel are important enough to be called out here.

### Using Pull Requests

See [pull requests on github](https://help.github.com/articles/about-pull-requests/)

### Standards For Python Code

  - **Write Python 3 compatible code.**

    Follow the Python and dependency requirements in
    [Supported versions](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/SUPPORTED_VERSIONS.md)
    for the branch you are working on. Those are development requirements,
    not a list of the versions deployed to production.

<!-- end list -->

  - **Follow the [Python Style Guide](http://www.python.org/dev/peps/pep-0008/). Read the whole
    thing, as it is full of useful advice.**

    This saves us from arguing over which of our personal styles should
    be used. Code that does not meet these guidelines will not be
    allowed through code review. If you find existing code that does not
    comply, please consider cleaning it up. Do not consider it an excuse
    to write more non-compliant code.

<!-- end list -->

  - **Read [Python Idioms and Anti-Idioms](http://docs.python.org/howto/doanddont.html)**

    And do what it says :-)

<!-- end list -->

  - **Read the [Docstring Guide](http://www.python.org/dev/peps/pep-0257/)**

    And do what it says :-)

<!-- end list -->

  - **Always place one space after each comma separating function
    arguments.**
    
    Unless of course there's a newline. For some reason this is not
    mentioned in the style guide, although all examples there follow it.

<!-- end list -->

  - **When breaking a statement across two lines, if there is no obvious
    way to indent it, indent ***two*** characters ***more*** than the start
    of the statement.**

    This makes it clear that the continued statement is not another
    indented block. When possible, line up continued statements by
    lining up arguments vertically, or the continued operand in an
    expression with the operand on the previous line. But when no such
    rule applies, use two extra spaces. Examples:

    Breaking with an "obvious" indentations scheme of lining up operands vertically:

    ```
    foo = (bar.some_numeric_thingy +
           some_other_number)
    ```

    Breaking when there is no obvious indentations scheme (so two spaces are used):

    ```
    SomeClass.some_list_of_things[indexy_bit].big_long_method_call(
      some_long_variable_name)
    ```

    Note that it's often better to just break things up into multiple statements by using a few local variables in these situations:

    ```
    thingy = SomeClass.some_list_of_things[indexy_bit]
    thingy.big_long_method_call(some_long_variable_name)
    ```

  - **Do not use global variables. Ever.**

    If for some reason you feel you must do this, you must get approval
    from the Head Programmer first. The current acting Head Programmer
    is unlikely to approve such a thing. If 3rd-party libraries or
    frameworks rely on global variables, you may of course use them as
    required.

<!-- end list -->

  - **Make everything portable, and especially use `os.path` when working with files and directories.**

    The project currently has only three active developers and a shared
    test area, but already needs to run on MacOS, Windows and Linux. We
    also do not yet know what our hosting environment will be. So don't
    do anything that will limit us.

<!-- end list -->

  - **When capturing from regular expressions, use named capture groups, not positional groups.**

    This make regular expressions more robust if the string ever changes
    and capture groups get reordered. Additionally, while the regexp
    itself is a bit more cluttered, the intention of the capture groups
    is much more clear. Examples:

    Bad:

    ```
    m = re.search(r'foo:\s*(\w*), (\w*)', target)
    foo = m.groups()[1]
    bar = m.groups()[2]
    ```

    Good:

    ```
    m = re.search(r'foo:\s*(?P<foo>\w*), (?P<bar>\w*)', target)
    foo = m.group('foo')
    bar = m.group('bar')
    ```

### For Django Models

  - **Do not refer to Views, Templates or site URLs.**
    
    Models are pure data representation. They should present what is in
    the database, and sometimes expose methods that make that data
    easier to work with. But they should essentially be unaware of the
    higher layers of the application. Note that model fields that
    contain URLs because the database contains URLs are OK. These are
    generally external links anyway (like the URL field for publishers).

<!-- end list -->

  -
    There is one notable exception to this rule, which is the
    get_absolute_url() method which is a Django convention for models.
    The Head Programmer does not like this method, because it ties the
    model representation to a single URL when we may wish to have
    several different URLs (for instance, one for display purposes, and
    one for REST API purposes). However, given that parts of Django
    expect this convention, it may be implemented and the basic display
    URL for the model should be used.

### For Django Views

  - **Use named groups in the URL conf for argument passing.**

    This makes view invocation more robust.

<!-- end list -->

  - **Use named URLs to disambiguate reverse mappings.**

    This supports better abstraction when code needs to look up URLs.

### For Django Templates

  - **We are still developing our template style**

    Suggestions appreciated. For now, stick with the following rules,
    and when you're working on a template that doesn't already conform,
    please try to leave it in better shape than you found it.

<!-- end list -->

  - **Template tags should have exactly one space inside of the enclosing
    punctuation**

    Example: ` {% if bar %}  `<span class="data">`{{ foo }}`</span>`  {%
    endif %} `

<!-- end list -->

  - **Use two-space indentations**

    It's easy to get a lot of indentations in these things, so let's not
    get carried away.

<!-- end list -->

  - **Indent HTML and Django template tags independently**

    Trying to keep up with one indentation scheme results in weird
    misalignments when you just look at HTML or just look at template
    tags. So don't try. Indent all of your template tags consistently
    with each other. Indent all of your HTML tags consistently with each
    other. Don't worry if they don't make indentation sense together.

<!-- end list -->

  - **Please try to keep content within 80 columns, but do not go through
    confusing contortions in the process.**

    In other words, if you've got long URLs or if you need to string
    things together due to the vagaries of how Django's template engine
    performs substitutions, go ahead and let the line be as long as it
    needs to be. Sometimes, due to how Django templates treat space,
    this can be very long indeed.

### For HTML

  - **Use 2-character indentation for each nesting level.**

### For CSS

  - **All CSS goes in external style sheets.**

    When modifying styles dynamically, it is better to modify the
    element's class(es) than set styles directly.

<!-- end list -->

  - **Classes and IDs are always lower_case_separated_by_underscores.**

<!-- end list -->

  - **Colors are always associated with class names that define an
    elements role in the color scheme.**

    i.e. background, foreground, hilight, etc. Actual list TBD.

### For JavaScript

We have not yet determined how and to what extent we want to use
JavaScript. Please discuss any ideas with the Head Programmer first.
Input on this topic is welcome.

### For Perl Code

  - **Where possible, be compatible with the Python standards listed above.**

    Exceptions are obvious language community differences such as
    packages being CamelCase in Perl while they are lower_case in
    Python. Use Perl-style package names for Perl packages. Other
    exceptions should be documented here as they are noted.

## Historical Note

Some interesting historical info that used to be on this page but became
outdated enough to be confusing has been moved to [Tech
Archive](https://docs.comics.org/wiki/Tech_Archive).
