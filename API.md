# Grand Comics Database REST API

Use **API v2** for new integrations. The public catalog API is read-only.
[API v1](#api-v1-legacy) remains available for existing clients.

- [Get started](#v2-quick-start)
- [Authenticate and handle rate limits](#v2-authentication)
- [Read responses and filter results](#v2-responses-pagination-and-filters)
- [Synchronize and cache data](#v2-incremental-sync-and-caching)
- [Find an endpoint](#v2-endpoint-reference)
- [Move a client from v1 to v2](#migrating-from-v1-to-v2)

## API v2

The base URL is [https://www.comics.org/api/v2/](https://www.comics.org/api/v2/).
Use HTTPS and keep the trailing slash on endpoint URLs. The public API exposes
published GCD catalog data, not personal My Comics collections or reading
orders. The catalog endpoints do not accept writes.

Use this page for workflows and examples. Use the live schema for exact fields,
data types, and filters for each operation:

- [Swagger UI](https://www.comics.org/api/v2/schema/swagger-ui/) to try operations interactively.
- [OpenAPI YAML](https://www.comics.org/api/v2/schema/) or
  [OpenAPI JSON](https://www.comics.org/api/v2/schema/?format=json) for tools that
  consume the schema.

### V2 quick start

Set the base URL without a trailing slash, then use the root to discover
resources. Ask for JSON explicitly; a browser can receive the browsable HTML
interface instead.

```sh
GCD_API_BASE_URL='https://www.comics.org/api/v2'

curl -sS -H 'Accept: application/json' "$GCD_API_BASE_URL/"
```

Find series with Batman in the title, starting in 2011, published in the US
and in English. The `name` filter matches a substring; use the publisher,
language, country, and starting year to narrow down similar titles.

```sh
curl -sS -H 'Accept: application/json' --get "$GCD_API_BASE_URL/series/" \
  --data-urlencode 'name=Batman' \
  --data 'year_began=2011&country=us&language=en&page_size=5'
```

Pick the Series ID from `results[].id`. For example, `61067` is one of the
Batman series that starts in 2011. Use its ID to find issue number `1`
without variants:

```sh
curl -sS -H 'Accept: application/json' \
  "$GCD_API_BASE_URL/issues/?series=61067&number=1&variant_of=false&page_size=5"
```

Take the Issue ID from `results[].id`, not from `number`. The list above
returns Issue `878149`. Look up that ID for the full record:

```sh
curl -sS -H 'Accept: application/json' "$GCD_API_BASE_URL/issues/878149/"
```

Issue detail includes nested `stories`. Series detail includes
`active_issue_ids`, which can include variants. Both list and detail Issue
responses can contain a `cover_url`. It is an empty string when a cover is
unavailable, and some cover URLs are signed and can expire. There is no
standalone Covers API in v2.

### V2 authentication

You can read the public catalog without signing in, subject to the anonymous
limit. For a script or application, use token authentication. Basic
authentication is also supported, and a signed-in browser can use its existing
GCD session.

Use your regular GCD username and password to obtain a token. The request
below uses placeholders, not credentials:

```sh
curl -sS -X POST "$GCD_API_BASE_URL/auth/token/" \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  --data '{"username":"YOUR_USERNAME","password":"YOUR_PASSWORD"}'
```

The response is `{"token":"..."}`. Store the token securely and send the
`Authorization: Token ...` header on subsequent requests. The scheme is
`Token`, not `Bearer`.

```sh
# Load GCD_API_TOKEN from your local secret store before making this request.
curl -sS -H 'Accept: application/json' \
  -H "Authorization: Token $GCD_API_TOKEN" \
  "$GCD_API_BASE_URL/issues/256114/"
```

For a manual Basic-auth check, `curl -u YOUR_USERNAME` prompts for your
password. Use HTTPS for both methods. Do not put passwords or tokens in
source code, URLs, logs, or issue reports. Session authentication uses the
existing browser cookie; a client does not need to automate a browser login
to use the public catalog.

#### V2 rate limits

| Authentication | Limit |
| --- | --- |
| Anonymous | 30 requests per hour per IP address |
| Token or Basic | 2,000 requests per day per user, shared by Token and Basic |
| Session | 2,000 requests per day per user, in a separate session bucket |

These limits can change. On `429 Too Many Requests`, honor `Retry-After` when
present and back off. Avoid running large parallel scans or retry loops.

### V2 responses, pagination, and filters

Request JSON with `Accept: application/json` or `?format=json`. Data endpoints
also support YAML and a browsable HTML view. Detail requests return one object.
List requests usually look like this simplified example:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [{"id": 61067, "name": "Batman", "year_began": 2011}]
}
```

The default page size is 50. Use `page_size` to request up to 200 entries and
`page` to select a page. Follow the returned `next` URL until it is `null`
instead of constructing links or relying on `count`. Some Issue, Story, and
Reprint requests filtered by modification time intentionally return
`"count": null`. List and detail fields can differ; check the schema before
assuming a field is available in a list response.

Combine filters with `&`. Most relationship filters take numeric GCD IDs;
country and language filters use codes such as `us` and `en`. Where
supported, `created` and `modified` time ranges use `__gt`, `__gte`,
`__lt`, or `__lte` with ISO 8601 timestamps. There is no public `ordering`
parameter. Use the order the server returns and keep the same filters when
traversing pages.

Some useful distinctions:

- For Series, `name` is a case-insensitive substring filter. The schema also lists
  `search` for ranked title matching. Use `name` for the examples on this page:
  ranked requests returned a server error in production checks.
- For Issues, filter `variant_of` with `true` or `false`. It is not a filter
  by parent ID. In an Issue response, `variant_of` is the parent Issue ID
  or `null`. Treat Issue numbers as strings, not integers.
- Use `on_sale_iso_week=YYYY-Www` for an Issue on-sale week, such as
  `on_sale_iso_week=2025-W12`. Zero-pad single-digit weeks. On-sale dates and
  key dates are different; older entries can have incomplete date information.
- Creator birth and death date range filters accept `YYYY`, `YYYY-MM`, or
  `YYYY-MM-DD`. The response uses partial-date objects, not plain date strings.
  `death_date__isnull` tests whether a date is recorded; it does not establish
  whether someone is living.

| Status | What to do |
| --- | --- |
| `200 OK` | Read the result or page. A valid filter can return no matches. |
| `304 Not Modified` | Reuse the stored response body for that request. |
| `400 Bad Request` | Check input and any field-specific error messages. |
| `401 Unauthorized` / `403 Forbidden` | Check the authentication method and access. |
| `404 Not Found` | Check the URL and ID; not all records are available publicly. |
| `405 Method Not Allowed` / `406 Not Acceptable` | Check the HTTP method or requested response format. |
| `429 Too Many Requests` | Honor `Retry-After` when present and back off. |

Errors often include a `detail` message; filter validation errors can be keyed
by parameter. Check the status and content type before parsing a body as JSON.

### V2 incremental sync and caching

Use `modified__gte` and `modified__lt` to fetch a bounded time window on
resources that support them. This example uses a small, scoped historical
window; substitute your own times and Series ID:

```sh
curl -sS -H 'Accept: application/json' --get "$GCD_API_BASE_URL/issues/" \
  --data 'series=61067&page_size=10' \
  --data-urlencode 'modified__gte=2026-01-01T00:00:00Z' \
  --data-urlencode 'modified__lt=2026-01-02T00:00:00Z'
```

Process each page by stable GCD ID and save the new checkpoint only after all
pages succeed. Use a small overlap between sync windows and deduplicate or
upsert by ID. The public results are not a point-in-time snapshot or a deletion
feed. A record can disappear from the public API; its absence in an
incremental response alone does not tell you it was deleted. For a full catalog
copy, sign in and see the [GCD data download page](https://www.comics.org/download/)
for the download and its terms rather than repeatedly scanning broad API lists.

When a response provides an `ETag`, send it back in `If-None-Match` when
requesting the same URL, including its filters and page parameters.
`Last-Modified` and `If-Modified-Since` are an alternative when available. A
matching validator can return `304 Not Modified` with no body. Keep cached
responses separated by requested format and authentication context.

### V2 endpoint reference

Use `GET /api/v2/<resource>/` for a list and
`GET /api/v2/<resource>/<id>/` for one record. The links below open the matching
list operation in Swagger. Examples are filter suggestions, not fixed result
sets. Date, paging, and other filters are listed under each operation.

| Resource | When to use it | Useful filters |
| --- | --- | --- |
| [Series](https://www.comics.org/api/v2/schema/swagger-ui/#/series/series_list) | Find a title or starting year and get Series IDs. | `name`, `year_began`, `year_ended`, `publisher`, `country`, `language`, `publication_type` |
| [Issues](https://www.comics.org/api/v2/schema/swagger-ui/#/issues/issues_list) | Find issues of a Series or look up an ISBN, barcode, or on-sale week. | `series`, `number`, `isbn`, `barcode`, `variant_of`, `on_sale_iso_week`, date ranges |
| [Stories](https://www.comics.org/api/v2/schema/swagger-ui/#/stories/stories_list) | Find sequences, credits, and character data by Issue or Series. | `issue`, `issue__series`, `title`, `type`, `genre` |
| [Publishers](https://www.comics.org/api/v2/schema/swagger-ui/#/publishers/publishers_list) | Find publishing organizations. | `name`, `country`, `year_began`, `year_ended` |
| [Indicia Publishers](https://www.comics.org/api/v2/schema/swagger-ui/#/indicia-publishers/indicia_publishers_list) | Look up publishers as credited in indicia. | `name`, `parent`, `country`, `is_surrogate` |
| [Indicia Printers](https://www.comics.org/api/v2/schema/swagger-ui/#/indicia-printers/indicia_printers_list) | Look up printers as credited in indicia. | `name`, `parent`, `country`, `year_began`, `year_ended` |
| [Brand Groups](https://www.comics.org/api/v2/schema/swagger-ui/#/brand-groups/brand_groups_list) | Find publisher brand families. | `name`, `parent`, `year_began`, `year_ended` |
| [Brands](https://www.comics.org/api/v2/schema/swagger-ui/#/brands/brands_list) | Find individual brands and emblems. | `name`, `generic`, `group`, `publisher` |
| [Creators](https://www.comics.org/api/v2/schema/swagger-ui/#/creators/creators_list) | Find a creator by name or recorded biographical data. | `name`, `birth_country`, date ranges |
| [Characters](https://www.comics.org/api/v2/schema/swagger-ui/#/characters/characters_list) | Find characters by name, language, or universe. | `name`, `language`, `universe`, first-publication year range |
| [Groups](https://www.comics.org/api/v2/schema/swagger-ui/#/groups/groups_list) | Find teams or other named groups. | `name`, `language`, `universe`, first-publication year range |
| [Universes](https://www.comics.org/api/v2/schema/swagger-ui/#/universes/universes_list) | Find fictional universes or multiverse associations. | `name`, `designation`, `multiverse`, `year_first_published` |
| [Features](https://www.comics.org/api/v2/schema/swagger-ui/#/features/features_list) | Find indexed features. | `name`, `feature_type`, `language`, `genre`, `year_first_published` |
| [Reprints](https://www.comics.org/api/v2/schema/swagger-ui/#/reprints/reprints_list) | Find recorded reprint links in either direction. | `origin_issue`, `origin_issue__series`, `origin_story`, `target_issue`, `target_issue__series`, `target_story` |
| [Story Arcs](https://www.comics.org/api/v2/schema/swagger-ui/#/story-arcs/story_arcs_list) | Find arcs by name and see their linked stories in the detail record. | `name` |
| [Awards](https://www.comics.org/api/v2/schema/swagger-ui/#/awards/awards_list) | Find awards and look up recipients of a specific award. | `name` |
| [Series Bonds](https://www.comics.org/api/v2/schema/swagger-ui/#/series-bonds/series_bonds_list) | Find cataloged relationships between Series. | `origin`, `target`, `origin_issue`, `target_issue`, `bond_type` |

A few operations are worth calling out:

- **Awards:** `GET /api/v2/awards/<id>/recipients/` is a separate paginated list.
  Filter by `recipient_type` (`creator`, `issue`, `series`, or `story`)
  and `award_year`. The returned recipient record uses `year`.
  See [award recipients](https://www.comics.org/api/v2/schema/swagger-ui/#/awards/awards_recipients_list).
- **Reprints:** Origin and target may be linked at the Issue level only, so
  `origin_story` or `target_story` can be `null`. A link is not a recursive
  chain of all related reprints.
- **Story Arcs:** Detail includes linked stories and their Issue references.
  There is no separate `/story-arcs/<id>/issues/` operation in the shipped API.
- **Search:** Choose a resource and its filters. There is no single
  cross-resource full-text endpoint.

Here are a few more request patterns. Results depend on the current catalog:

```http
GET /api/v2/stories/?issue=256114&page_size=5
GET /api/v2/reprints/?origin_issue=256114&page_size=5
GET /api/v2/awards/53/recipients/?recipient_type=creator&page_size=1
GET /api/v2/issues/?on_sale_iso_week=2025-W12&page_size=5
```

### Migrating from v1 to v2

V2 is not a drop-in URL replacement. It uses reusable query parameters,
plural resource names, and structured nested references. Compare both
schemas before relying on the same fields or on the same order.

| V1 request | V2 starting point |
| --- | --- |
| `/api/series/` and `/api/series/<id>/` | `/api/v2/series/` and `/api/v2/series/<id>/` |
| `/api/series/name/<name>/` | `/api/v2/series/?name=<name>` |
| `/api/series/name/<name>/year/<year>/` | `/api/v2/series/?name=<name>&year_began=<year>` |
| `/api/issue/<id>/` | `/api/v2/issues/<id>/` |
| `/api/series/name/<name>/issue/<number>/` | Look up the Series ID first, then use `/api/v2/issues/?series=<id>&number=<number>`. |
| Same issue lookup with `/year/<year>/` | Combine the Series ID and Issue number with `key_date__gte` and `key_date__lt` bounds. |
| `/api/issue/on_sale_weekly/2025/week/12/` | `/api/v2/issues/?on_sale_iso_week=2025-W12` |
| `/api/publisher/` and `/api/publisher/<id>/` | `/api/v2/publishers/` and `/api/v2/publishers/<id>/` |

There is no one-for-one v2 replacement for the v1 Series Overview.
Use Series detail for IDs, then request the Issue or Story data you need.
Use Basic or Token authentication for v2 integrations, and follow `next`
rather than assuming v1 and v2 have the same page shape.

For help, use [gcd-tech](https://groups.google.com/g/gcd-tech). Include the
URL, HTTP status, and a minimal example with credentials and tokens removed.

## API v1 (legacy)

The legacy API is available at [www.comics.org/api/](https://www.comics.org/api/).
Existing v1 clients can continue using the endpoints below, but the response
fields and formats should not be treated as stable.

July 31, 2027 is the proposed date to deprecate API v1, subject to maintainer
confirmation. It is not a scheduled removal date.

API v1 supports BasicAuthentication and SessionAuthentication. See the
[Django REST framework authentication guide](https://www.django-rest-framework.org/api-guide/authentication/).
Rate limits apply and can change. Registered accounts have higher limits than
anonymous requests. Anonymous access, when available, is intended for testing
and may be disabled. Requests that exceed the applicable limit return
`429 Too Many Requests`.

### Schema Information

- [Swagger UI](https://www.comics.org/api/schema/swagger-ui/)
- [Download the YAML schema](https://www.comics.org/api/schema/)

### Series

List series at [`/api/series/`](https://www.comics.org/api/series/).
Search for series whose names contain a term at
`https://www.comics.org/api/series/name/<name>/`. For example, search for
[Batman](https://www.comics.org/api/series/name/Batman/) or narrow the results
to series beginning in [2000](https://www.comics.org/api/series/name/Batman/year/2000/).

To retrieve a series by ID, use `https://www.comics.org/api/series/<id>/`.
For example, see [series 7096](https://www.comics.org/api/series/7096/).
The response includes basic series data, issue IDs, and issue descriptors.

### Issues

Search by series name and issue number at
`https://www.comics.org/api/series/name/<name>/issue/<number>/`. For example,
look up [Batman #12](https://www.comics.org/api/series/name/Batman/issue/12/).
If an issue has a key date, you can also filter by its year, as in
[Batman #12 in 2000](https://www.comics.org/api/series/name/Batman/issue/12/year/2000/).

To retrieve an issue by ID, use `https://www.comics.org/api/issue/<id>/`.
For example, see [issue 256114](https://www.comics.org/api/issue/256114/).
The response includes basic issue data, stories and credits, and the cover URL.
Linked credits and characters are represented as text.

#### On Sale Weekly

Use `https://www.comics.org/api/issue/on_sale_weekly/<year>/week/<week>/` to
list issues with an on-sale date in a given ISO week. For example, see
[week 12 of 2025](https://www.comics.org/api/issue/on_sale_weekly/2025/week/12/).
The year and week follow ISO 8601 week numbering (Monday to Sunday).

### Future Work

New API work is focused on v2. The
[API v1 source](https://github.com/GrandComicsDatabase/gcd-django/tree/beta/apps/api)
remains available in the GCD repository.
