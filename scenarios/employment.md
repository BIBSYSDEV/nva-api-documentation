# Employments

> [!NOTE]
> The `/cristin/` prefix in the paths below will be removed at some point. For example,
> `/cristin/person/{identifier}/employment` will become `/person/{identifier}/employment`.
>
> The identifiers, position codes and other values in the examples are only examples. Replace them
> with your own values.

This scenario is for institutions that keep the employments of their staff up to date in NVA. A
client can find the person identifier (Cristin identifier) of a person, and read, create and
update that person's employments **at its own institution**.

The steps are:

1. [Get an access token](#access-token)
2. [Find the person identifier](#find-the-person-identifier) if not known
3. [List the person's employments](#list-employments) at your institution
4. [Create an employment](#create-an-employment), or [update an employment](#update-an-employment)

```mermaid
sequenceDiagram
    Client->>AuthServer: POST /oauth2/token
    AuthServer->>Client: Access token
    Client->>API: GET /cristin/person/{identifier}/employment
    API->>Client: Employments at your institution
    alt New employment
        Client->>API: POST /cristin/person/{identifier}/employment
        API->>Client: 201 Created
    else Changed employment
        Client->>API: PATCH /cristin/person/{identifier}/employment/{employmentId}
        API->>Client: 204 No Content
    end
```

## Access token

Follow [Authenticating](authenticating/index.md) to get an access token. Looking up a person by
national identity number and working with employments need separate scopes, which are given with
separate access tokens. For each request, use the access token that gives access to that endpoint.

Your client is connected to one institution when it is created. Every request is limited to that
institution: you only see, create and change employments there.

## Find the person identifier

Employments are tied to the person identifier. There are several ways to find it, and some of them are described below.

### By keeping your own mapping

In the long run, it is probably best to keep your own mapping between your persons and their
person identifiers. Once you have found a person's identifier, for example with one of the ways
above, store it in your own system. Then you can go straight to the employment endpoints next time,
without looking the person up again.

It may also be a good idea to make the person identifier part of your routine when onboarding new
employees, so that it is added to your records from the start.

### By national identity number

Looking up a person by national identity number requires its own access token. If you have a valid
reason to use this lookup, you can request such a token as described in
[Authenticating](authenticating/index.md).

The national identity number is sent in the request body.

```http request
POST /cristin/person/identityNumber
Host: api.nva.unit.no
Authorization: Bearer <your access token>
Content-Type: application/json
Accept: application/json

{
  "type": "NationalIdentificationNumber",
  "value": "{national-identity-number}"
}
```

Example response:
```json
{
  "@context": "https://example.org/person-context.json",
  "id": "https://api.nva.unit.no/cristin/person/99999",
  "type": "Person",
  "names": [
    { "type": "PreferredFirstName", "value": "Ola" },
    { "type": "PreferredLastName", "value": "Nordmann" },
    { "type": "FirstName", "value": "Kjell Ola" },
    { "type": "LastName", "value": "Nordmann" }
  ]
}
```

The last part of `id` is the person identifier (`99999` above), used in the requests below. The response
contains only the person's `id` and `names`.

### By listing persons at your institution

You can list the persons at an organization, and find the person identifier of each of them.

1. Use the organization identifier of your institution, e.g. `20754.2.0.0`. The identifier is always
   four numbers separated by dots.
2. Fetch the first page of persons. `results` is the number of persons per page, and `page` is the
   page number, starting at 1.
3. Follow `nextResults` in each response to fetch the next page, until `nextResults` is empty or missing.
4. For each person, the last part of `id` is the person identifier. Use `names` and
   `affiliations` to match the person with your own records.

```http request
GET /cristin/organization/20754.2.0.0/persons?page=1&results=100
Host: api.nva.unit.no
Accept: application/json
```

Example response:
```json
{
  "@context": "https://example.org/person-search-context.json",
  "id": "https://api.nva.unit.no/cristin/organization/20754.2.0.0/persons?page=1&results=100",
  "size": 150,
  "firstRecord": 1,
  "nextResults": "https://api.nva.unit.no/cristin/organization/20754.2.0.0/persons?page=2&results=100",
  "previousResults": "",
  "hits": [
    {
      "id": "https://api.nva.unit.no/cristin/person/99999",
      "type": "Person",
      "identifiers": [
        { "type": "CristinIdentifier", "value": "99999" }
      ],
      "names": [
        { "type": "FirstName", "value": "Ola" },
        { "type": "LastName", "value": "Nordmann" }
      ],
      "affiliations": [
        {
          "type": "Affiliation",
          "organization": "https://api.nva.unit.no/cristin/organization/20754.2.0.0",
          "active": true,
          "role": {
            "type": "Role",
            "labels": { "en": "Researcher", "nb": "Forsker" }
          }
        }
      ]
    }
  ]
}
```

`size` is the total number of persons, across all pages. The list can be narrowed with
`name=<name>`, and sorted with `sort=name` or `sort=id`.

## List employments

```http request
GET /cristin/person/99999/employment
Host: api.nva.unit.no
Authorization: Bearer <your access token>
Accept: application/json
```

Example response:
```json
{
  "@context": "https://example.org/person-employment-search-context.json",
  "id": "https://api.nva.unit.no/cristin/person/99999/employment",
  "size": 1,
  "hits": [
    {
      "id": "https://api.nva.unit.no/cristin/person/99999/employment/1234",
      "type": "https://api.nva.unit.no/cristin/position#1087",
      "organization": "https://api.nva.unit.no/cristin/organization/20754.2.0.0",
      "startDate": "2017-12-01T00:00:00Z",
      "endDate": "2019-12-31T00:00:00Z"
    }
  ]
}
```

Only employments at your own institution are returned. The person may have employments at other
institutions that you do not see. If the person has no employments at your institution, `hits` is
empty.

## The employment fields for POST and PATCH

| Field | Description |
|---|---|
| `type` | The position, as a URI ending in `#<position code>`. Get the position codes from `GET /cristin/position?active=true`, and use the `id` of a position. |
| `organization` | The unit (or institution) the person is employed at, e.g. `https://api.nva.unit.no/cristin/organization/20754.2.0.0`, or just the identifier, e.g. `20754.2.0.0`. Must be at your own institution. |
| `startDate` | Start of the employment, as an ISO-8601 timestamp, e.g. `2024-01-01T00:00:00Z`. |
| `endDate` | Optional end of the employment, in the same format. Leave it out for an employment with no end date. |
| `fullTimeEquivalentPercentage` | Optional size of the position in percent, e.g. `80.0`. |

## Create an employment

```http request
POST /cristin/person/99999/employment
Host: api.nva.unit.no
Authorization: Bearer <your access token>
Content-Type: application/json
Accept: application/json

{
  "type": "https://api.nva.unit.no/cristin/position#1087",
  "organization": "https://api.nva.unit.no/cristin/organization/20754.2.0.0",
  "startDate": "2024-01-01T00:00:00Z",
  "endDate": "2026-12-31T00:00:00Z",
  "fullTimeEquivalentPercentage": 80.0
}
```

`type` and `organization` are required, and `organization` must be at your own institution. On
success you get `201 Created`, and the response body is the new employment, including its `id`.

## Update an employment

`PATCH` changes only the fields in the request body. Fields you leave out keep their value.

```http request
PATCH /cristin/person/99999/employment/1234
Host: api.nva.unit.no
Authorization: Bearer <your access token>
Content-Type: application/json

{
  "endDate": "2027-06-30T00:00:00Z"
}
```

On success you get `204 No Content`, with no response body.

To remove an employment's end date, so that it runs indefinitely, send `null`:
```json
{
  "endDate": null
}
```

Rules for updates:

* Data can not be removed. `endDate` is the only field that can be `null`; `null` for any other
  field gives `400 Bad Request`.
* Only employments at your own institution can be updated. An employment at another institution
  gives `403 Forbidden`.
* `organization` can be changed to another unit at your own institution, but not to another
  institution (`403 Forbidden`).
* An employment or person that does not exist gives `404 Not Found`.

## Ending and deleting employments

Employments can not be deleted through the API. To end an employment, set its `endDate` with
[`PATCH`](#update-an-employment).
