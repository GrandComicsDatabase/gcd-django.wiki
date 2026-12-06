## Overview

Use this guide when GCD is running locally and you want to find the code and
tests for a change. If you still need to set up GCD, start with
[Development Environment](https://github.com/GrandComicsDatabase/gcd-django/wiki/Development-Environment).
Use its sample catalog for the walkthroughs below. You don't need a full
database dump or Elasticsearch for either one.

### gcd-django

Most contribution work starts from
[`beta`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta) unless a
maintainer directs you elsewhere. The [repository README](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/README.md#workflow)
and [Branch Usage](https://github.com/GrandComicsDatabase/gcd-django/wiki/Branch_Usage)
cover contribution workflow. For API usage rather than API implementation,
see the [API wiki page](https://github.com/GrandComicsDatabase/gcd-django/wiki/API).

## Django

Start with the URL you used in the browser. The top-level
[`urls.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/urls.py)
includes each Django app's route configuration. Follow the matching route to
its view, then to the model, template, or API serializer it uses. The
[Django overview](https://www.djangoproject.com/) is a good introduction to
those pieces if you're new to the framework.

| If you're changing… | Start here |
| --- | --- |
| A public catalog page or catalog data | [`apps/gcd`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/gcd) for routes, views, and models; [`templates/gcd`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/templates/gcd) for the HTML. |
| A reservation, edit form, review queue, or approval | [`apps/oi`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/oi) for the online indexing workflow. Contributor accounts and permissions are under [`apps/indexer`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/indexer). |
| Search or an object picker | [`views/search.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/gcd/views/search.py) for structured query processing, [`views/search_preview.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/gcd/views/search_preview.py) for the Query Preview form, and [`views/search_haystack.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/gcd/views/search_haystack.py) for Everything search. [`apps/select`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/select) supplies shared filters and object selection. |
| An API endpoint or response | [`apps/api`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/api) for v1; [`apps/api_v2`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/api_v2) for v2. Check the correct version's routing, serializers, and tests. |
| Personal collections | [`apps/mycomics`](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/mycomics). |

Online *indexing* means contributors adding or correcting catalog records.
It is not the same as building the Elasticsearch search index. Published
catalog records are stored in MySQL. Everything search uses Elasticsearch via
Haystack, with index definitions in
[`apps/gcd/search_indexes.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/gcd/search_indexes.py).

## Walkthrough: trace a public Issue page

1. On your local site, use **Series Name** search for `[GCD DEV] Adventures`.
   Open the base Issue #1, `[GCD DEV] First Flight`, not its Direct Market
   Variant. Note the record ID in `/issue/<id>/`; it is not the printed
   number. View the page while signed out to see what visitors see.
2. In [`apps/gcd/urls.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/gcd/urls.py),
   find the `show_issue` route. It calls `details.issue()`, which loads the
   Issue and passes it to `show_issue()` in the
   [detail views](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/gcd/views/details.py).
3. Follow the view into [`tw_issue.html`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/templates/gcd/details/tw_issue.html).
   For example, the table of contents uses the indexed page total prepared by
   the view. [`test_issue_indexed_pages.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/gcd/tests/test_issue_indexed_pages.py)
   makes a request to that route and checks the total for ordinary and variant
   Issues. Start there if you are changing that behavior.

## Walkthrough: approve an Issue edit

Use your local sample catalog only. The [sample account table](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/docs/development/CORE_SETUP.md#ready-to-use-development-data)
lists the fixture logins. Don't use them on beta or production.

1. Sign in as the sample indexer `dexter_1234` and open the same Issue. Select
   **Edit** to reserve it, then **Edit Issue Fields**. Change the notes, save,
   and use **Preview** to check the staged edit. Select
   **Submit Changes For Approval**. The public Issue still shows the
   previously approved notes.
2. Sign out and sign in as the sample reviewer `editor`. Find the change in
   **Changes Pending Review** (`/queues/pending/`), select **Assign**,
   and review **Compare Changes**. Select **Approve**, then reload the
   public Issue to confirm it now shows the new notes.
3. To follow that path in the code, open
   [`apps/oi/urls.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/oi/urls.py).
   The reservation and changeset routes lead to
   [`apps/oi/views.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/oi/views.py).
   The [editing models](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/oi/models.py)
   keep pending edits in revisions grouped by a `Changeset`. Preview passes
   revision data to the shared Issue renderer. Approval checks the assigned
   reviewer and changeset state, then applies the approved revision to the
   published catalog record. A form save is not the same as approval.
4. For a related regression, see
   [`test_reserve_after_approval.py`](https://github.com/GrandComicsDatabase/gcd-django/blob/beta/apps/oi/tests/test_reserve_after_approval.py).
   It checks that a later reservation starts from the approved values. For
   changes to the editor flow, check both the pending Preview and the published
   page after approval; one can be correct while the other is wrong.

From the repository root, the following commands run the two focused test
modules with the default Docker setup. For native or Dev Container, use the
equivalent test command in the [setup guide for your runtime](https://github.com/GrandComicsDatabase/gcd-django/wiki/Development-Environment).

```sh
./bin/dev test apps/gcd/tests/test_issue_indexed_pages.py -q
./bin/dev test apps/oi/tests/test_reserve_after_approval.py -q
```

## gcd-historical-archive

The [gcd-historical-archive](https://github.com/GrandComicsDatabase/gcd-historical-archive)
preserves older code, database migration scripts, and Bugzilla patches. Use it
for historical context, not for current setup instructions or as the starting
point for new contributions.
