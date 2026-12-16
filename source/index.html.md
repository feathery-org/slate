---
title: Feathery API Reference

language_tabs: # must be one of https://git.io/vQNgJ
  - shell
  - python
  - javascript

toc_footers:
  - <a href='https://docs.feathery.io/develop/api-authentication'>API authentication guide</a>

includes:
  - errors

search: true

code_clipboard: true
---

# Introduction

The Feathery API is organized around REST. Our API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can use our API to access and modify your Feathery resources - forms, fields, documents, and more.

# Base URL

The base URL for the Feathery API depends on the region your account is hosted in. Use the appropriate base URL for your region:

| Region | Base URL |
| --- | --- |
| US (default) | `https://api.feathery.io` |
| Canada | `https://api-ca.feathery.io` |
| Europe | `https://api-eu.feathery.io` |
| Japan | `https://api-jp.feathery.io` |
| Australia | `https://api-au.feathery.io` |

<aside class="notice">
All API examples in this documentation use <code>https://api.feathery.io</code> (the US region). Replace it with your region's base URL if applicable.
</aside>

# Authentication

```python
import requests

url = "https://api.feathery.io/oauth/token"
data = {"grant_type": "client_credentials"}
result = requests.post(url, auth=("<CLIENT ID>", "<CLIENT SECRET>"), data=data)
print(result.json())
```

```shell
curl "https://api.feathery.io/oauth/token" \
    -u "<CLIENT ID>:<CLIENT SECRET>" \
    -d grant_type=client_credentials
```

```javascript
const url = "https://api.feathery.io/oauth/token";
const headers = {
  Authorization: "Basic " + btoa("<CLIENT ID>:<CLIENT SECRET>"),
  "Content-Type": "application/x-www-form-urlencoded",
};
const options = { headers, method: 'POST', body: "grant_type=client_credentials" };
fetch(url, options)
  .then((response) => response.json())
  .then(result => console.log(result));
```

> The above command returns an access token like this:

```json
{
  "access_token": "fthr_oat_...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "forms:read submissions:read"
}
```

Authenticate with an OAuth app or a personal access token, and send it as a Bearer token:

`Authorization: Bearer <TOKEN>`

- **OAuth apps** are for servers and integrations, and belong to your organization. Exchange the client ID and secret for an access token, which lasts 1 hour.
- **Personal access tokens** are for your own scripts and tools. They act as you, limited by your role.

Both are limited to the access you choose and expire on their own. In the Developer tab of your Feathery settings, admins create OAuth apps and any member creates personal access tokens. See the [API authentication guide](https://docs.feathery.io/develop/api-authentication) for setup, access levels and errors.

<aside class="warning">
API keys are deprecated. They have full access to their mode and never expire. Use an OAuth app or a personal access token instead. Responses to requests made with an API key include a <code>Deprecation</code> header.
</aside>

Existing integrations can still send an API key, which is specific to a mode (Live or Test):

`Authorization: Token <API KEY>`

<aside class="notice">
Most examples in this reference send an API key. For endpoints that accept OAuth apps or personal access tokens, replace <code>Token &lt;API KEY&gt;</code> with <code>Bearer &lt;TOKEN&gt;</code>. To <a href="#issue-an-external-review-link">issue</a>, <a href="#revoke-an-external-review-link">revoke</a> or <a href="#list-external-review-links">list</a> external review links, or to <a href="#list-external-review-link-events">read their history</a>, use an organization OAuth app with the <code>review_links:write</code> scope. These endpoints only accept an API key: Rotate API Key, <code>GET /api/form/submission/batch/&lt;form_id&gt;/</code> (use <code>GET /api/form/submission/</code>) and <code>/api/form/hidden_field/</code> (use <code>/api/field/hidden/</code>).
</aside>

## Rotate API Key

```python
import requests

url = "https://api.feathery.io/api/account/rotate_key/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.patch(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/account/rotate_key/" \
    -X PATCH \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/account/rotate_key/";
const headers = {
  Authorization: "Token <API KEY>",
};
const options = { headers, method: 'PATCH' };
fetch(url, options)
  .then((response) => response.json())
  .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "old_api_key": "<API KEY>",
  "new_api_key": "<API KEY>"
}
```

Rotate your Feathery API key. The rotated key is the one used to authenticate the request.

<aside class="warning">
The old key stops working right away, so anything still using it fails until you update it. OAuth apps avoid this: each one can have two active secrets, so you can deploy a new secret before revoking the old one.
</aside>

### HTTP Request

`PATCH https://api.feathery.io/api/account/rotate_key/`

### Response Body

The response will be an object containing the following parameters.

| Parameter   | Type   | Description                             |
|-------------|--------|-----------------------------------------|
| old_api_key | String | The former API key that was rotated out |
| new_api_key | String | The new API key that is in effect       |

# Account

## Retrieve Account Information

```python
import requests

url = "https://api.feathery.io/api/account/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/account/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/account/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "team": "my-team-name",
  "accounts": [
    {
      "email": "user@company.com",
      "role": "admin",
      "id": "<ACCOUNT ID>"
    }
  ]
}
```

Retrieve your Feathery account information.

### HTTP Request

`GET https://api.feathery.io/api/account/`

### Response Body

The response will be an object containing the following parameters.

| Parameter | Type   | Description                               |
|-----------|--------|-------------------------------------------|
| team      | String | The name of your team in Feathery         |
| accounts  | Array  | List of accounts that belong to your team |

## Invite Accounts

```python
import requests

url = "https://api.feathery.io/api/account/invite/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.post(url, headers=headers, json=[{"email": "new@invite.com"}])
print(result.json())
```

```shell
curl "https://api.feathery.io/api/account/invite/" \
    -X POST \
    -d "[{'email': 'new@invite.com'}]" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/account/invite/";
const data = [{email: 'new@invite.com'}];
const headers = {
  Authorization: "Token <API KEY>",
  "Content-Type": "application/json"
};
const options = {
  headers,
  method: 'POST',
  body: JSON.stringify(data)
};
fetch(url, options)
  .then((response) => response.json())
  .then(result => console.log(result));
```

Invite new users to your Feathery team.

### HTTP Request

`POST https://api.feathery.io/api/account/invite/`

### Request Body Parameters
An array of objects with the following parameters, where each object is a new
user to invite:

| Parameter                             | Type                  | Description                                                              |
|---------------------------------------|-----------------------|--------------------------------------------------------------------------|
| email                                 | string                | The email of the new user to invite                                      |
| role                                  | string (optional)     | Either 'admin', 'editor', or 'viewer'. Defaults to 'admin'.              |
| permission_edit_form_results          | boolean (optional)    | If they're allowed to edit form results. Defaults to true.               |
| permission_invite_collaborators       | boolean (optional)    | If they're allowed to invite form collaborators. Defaults to true.       |
| permission_edit_collaborator_template | boolean (optional)    | If they're allowed to edit form collaborator settings. Defaults to true. |
| permission_edit_logic                 | boolean (optional)    | If they're allowed to edit form custom logic rules. Defaults to true.    |
| permission_edit_theme                 | boolean (optional)    | If they're allowed to edit form themes. Defaults to true.                |
| user_groups                           | string\[\] (optional) | An array of user group names to add the invited account to               |

### Response Body

The response will be an object containing the following parameters.

| Parameter | Type   | Description                               |
|-----------|--------|-------------------------------------------|
| team      | String | The name of your team in Feathery         |
| accounts  | Array  | List of accounts that belong to your team |

## Edit Account

```python
import requests

url = "https://api.feathery.io/api/account/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.patch(url, headers=headers, json=[{"email": "user@invite.com", "role": "viewer"}])
print(result.json())
```

```shell
curl "https://api.feathery.io/api/account/invite/" \
    -X PATCH \
    -d "[{'email': 'user@invite.com', 'role': 'viewer'}]" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/account/invite/";
const data = [{email: 'user@invite.com', role: 'viewer'}];
const headers = {
  Authorization: "Token <API KEY>",
  "Content-Type": "application/json"
};
const options = {
  headers,
  method: 'PATCH',
  body: JSON.stringify(data)
};
fetch(url, options)
  .then((response) => response.json())
  .then(result => console.log(result));
```

Edit a Feathery account.

### HTTP Request

`PATCH https://api.feathery.io/api/account/`

### Request Body Parameters
The following parameters can be specified in the request body.

| Parameter                             | Type               | Description                                                                          |
|---------------------------------------|--------------------|--------------------------------------------------------------------------------------|
| email                                 | string (optional)  | The email of the account to edit                                                     |
| account_id                            | UUID (optional)    | The ID of the account to edit. Either the account ID or the email must be specified. |
| role                                  | string (optional)  | Either 'admin', 'editor', or 'viewer'                                                |
| permission_edit_form_results          | boolean (optional) | If they're allowed to edit form results.                                             |
| permission_invite_collaborators       | boolean (optional) | If they're allowed to invite form collaborators.                                     |
| permission_edit_collaborator_template | boolean (optional) | If they're allowed to edit form collaborator settings.                               |
| permission_edit_logic                 | boolean (optional) | If they're allowed to edit form custom logic rules.                                  |
| permission_edit_theme                 | boolean (optional) | Iif they're allowed to edit form themes.                                             |

### Response Body

The response will be an object containing attributes of the account that was updated.

## Remove Account

```python
import requests

url = "https://api.feathery.io/api/account/uninvite/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.patch(url, headers=headers, json=[{"email": "new@invite.com"}])
print(result.json())
```

```shell
curl "https://api.feathery.io/api/account/uninvite/" \
    -X PATCH \
    -d "[{'email': 'new@invite.com'}]" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/account/uninvite/";
const data = [{email: 'new@invite.com'}];
const headers = {
  Authorization: "Token <API KEY>",
  "Content-Type": "application/json"
};
const options = {
  headers,
  method: 'PATCH',
  body: JSON.stringify(data)
};
fetch(url, options)
  .then((response) => response.json())
  .then(result => console.log(result));
```

Remove user from your Feathery team.

### HTTP Request

`PATCH https://api.feathery.io/api/account/uninvite/`

### Request Body Parameters

| Parameter  | Type              | Description                                                                                     |
|------------|-------------------|-------------------------------------------------------------------------------------------------|
| email      | String (Optional) | The email of the user to remove. Either the account ID or the email needs to be specified.      |
| account_id | String (Optional) | The account ID of the user to remove. Either the account ID or the email needs to be specified. |

### Response Body

The response will be an object containing the following parameters.

| Parameter | Type   | Description                               |
|-----------|--------|-------------------------------------------|
| team      | String | The name of your team in Feathery         |
| accounts  | Array  | List of accounts that belong to your team |

# Document Intelligence

## Extract Data from Documents
```python
import requests

url = "https://api.feathery.io/api/ai/run/<extraction_id>/";
headers = {"Authorization": "Token <API KEY>"}
files = [
    ('files', ('file1.txt', document_1, 'text/plain')),
    ('files', ('file2.txt', document_2, 'text/plain'))
]
data = {"files": files}
result = requests.post(url, files=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/ai/run/<extraction_id>/" \
    -X POST \
    -F "files=@file1.txt" \
    -F "files=@file2.txt" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/ai/run/<extraction_id>/";
const formData = new FormData();
formData.append('files', fs.createReadStream('file1.txt'));
formData.append('files', fs.createReadStream('file2.txt'));
const headers = { Authorization: "Token <API KEY>" };
const options = {
    headers, 
    method: 'POST',
    body: formData
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{"user_id": "<USER ID>"}
```
Extract data from documents you send to Feathery via API. 
The extraction must already be defined in your Feathery account, 
and you must have document intelligence enabled.

### HTTP Request

`POST https://api.feathery.io/api/ai/run/<extraction_id>/`

### URL Parameters

| Parameter     | Type   | Description                                                                      |
|---------------|--------|----------------------------------------------------------------------------------|
| extraction_id | String | The ID of the extraction to run, which is configured in your Feathery dashboard. |

### Request Body Parameters
Note that this needs to be formatted as a multipart/form-data request.

| Parameter | Type       | Description                                                       |
|-----------|------------|-------------------------------------------------------------------|
| files     | File Array | An array of files that will be parsed by the extraction for data. |
| webhook   | JSON string | Optional JSON string describing webhook delivery settings for extracted data (callback URL and wait behavior). |
| hub_association | JSON string | Optional. A [hub association object](#hub-association-object) as a JSON string. The run's documents, plus the PDF Feathery renders from any non-PDF document, are filed into that data hub record once the run is processed. |

`webhook` should be a JSON string with this structure:

```javascript
{
  "url": "string",
  "waitForBoundingBoxes": true,
  "waitForConfidenceScores": true
}
```

`webhook` JSON fields:

| Field                   | Type                 | Description                                                                            |
| ----------------------- | -------------------- | -------------------------------------------------------------------------------------- |
| url                     | String               | Callback URL where the extraction data payload will be sent.                           |
| waitForBoundingBoxes    | Boolean &#124; undefined | If `true`, waits for bounding boxes to be generated before dispatching the webhook.    |
| waitForConfidenceScores | Boolean &#124; undefined | If `true`, waits for confidence scores to be generated before dispatching the webhook. |

### Response Body

The response will be an object containing the following parameters.

| Parameter | Type   | Description                                                                |
|-----------|--------|----------------------------------------------------------------------------|
| user_id   | String | The new Feathery user / submission who the extracted data is stored under. |

## List Extractions

```python
import requests

url = "https://api.feathery.io/api/ai/extraction/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/ai/extraction/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/ai/extraction/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "Insurance Policy Extraction",
      "file_type": "image",
      "extraction_type": "commercial_auto",
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-02T00:00:00Z"
    }
  ]
}
```

List all extractions for your organization. Requires the Document Intelligence feature to be enabled on your account.

### HTTP Request

`GET https://api.feathery.io/api/ai/extraction/`

### Response Body

The response is a paginated object. Each `results` entry contains the following parameters.

| Parameter       | Type     | Description                                                                 |
|-----------------|----------|-----------------------------------------------------------------------------|
| id              | UUID     | The unique identifier of the extraction                                     |
| name            | String   | The name of the extraction                                                  |
| file_type       | Enum     | The type of files this extraction processes (`image`, `csv`, `meeting`, `ai_query`) |
| extraction_type | String   | A use-case-specific label for the extraction (e.g. `commercial_auto`)       |
| created_at      | Datetime | When the extraction was created                                              |
| updated_at      | Datetime | When the extraction was last updated                                         |

## Retrieve an Extraction

```python
import requests

url = "https://api.feathery.io/api/ai/extraction/<extraction_id>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/ai/extraction/<extraction_id>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/ai/extraction/<extraction_id>/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Insurance Policy Extraction",
  "file_type": "image",
  "extraction_type": "commercial_auto",
  "merge_files": false,
  "check_continuous_pages": false,
  "accept_spreadsheets": false,
  "confidence_scores_enabled": false,
  "context_rules": ["The document is a commercial auto insurance policy"],
  "file_sources": [
    {
      "id": "driver_license_upload",
      "internal_id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "source": "field",
      "type": "file_upload"
    }
  ],
  "file_filter_query": "",
  "page_filter": null,
  "queries": [
    {
      "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
      "question_type": "one_value",
      "entities": ["policy_number"],
      "criteria": "Extract the policy number from the declarations page",
      "data_validation_rules": [],
      "properties": {},
      "save_to_fields": [
        {
          "id": "policy_number_field",
          "internal_id": "d4e5f6a7-b8c9-0123-defa-234567890123",
          "source": "field",
          "type": "text_field"
        }
      ],
      "run_email_mode": "document_only",
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-01T00:00:00Z"
    }
  ],
  "variants": [],
  "rules": [],
  "integrations": [{"type": "webhook"}],
  "created_at": "2020-06-01T00:00:00Z",
  "updated_at": "2020-06-02T00:00:00Z"
}
```

Retrieve full configuration details for a single extraction, including all queries, variants, and active integrations.

### HTTP Request

`GET https://api.feathery.io/api/ai/extraction/<extraction_id>/`

### Response Body

| Parameter                 | Type         | Description                                                                                  |
|---------------------------|--------------|----------------------------------------------------------------------------------------------|
| id                        | UUID         | The unique identifier of the extraction                                                      |
| name                      | String       | The name of the extraction                                                                   |
| file_type                 | Enum         | The type of files processed (`image`, `csv`, `meeting`, `ai_query`)                         |
| extraction_type           | String       | A use-case-specific label for the extraction                                                 |
| merge_files               | Boolean      | Whether multiple uploaded files are merged before extraction                                 |
| check_continuous_pages    | Boolean      | Whether page continuity is validated across files                                            |
| accept_spreadsheets       | Boolean      | Whether spreadsheet files are accepted as input                                              |
| confidence_scores_enabled | Boolean      | Whether confidence scores are returned with extracted values                                 |
| context_rules             | String\[\]   | Global instructions or constraints provided to the AI during extraction                      |
| file_sources              | Array`<Obj>` | Field references whose uploaded files are used as extraction input (see below)               |
| file_filter_query         | String       | An optional filter expression to select which files are processed                            |
| page_filter               | Integer      | If set, only the first N pages of each document are processed                               |
| queries                   | Array`<Obj>` | The extraction queries (see below)                                                           |
| variants                  | Array`<Obj>` | Variant configurations that override queries or file sources for specific use cases (see below) |
| rules                     | Array`<Obj>` | Logic rules that run after extraction (see below)                                            |
| integrations              | Array`<Obj>` | Active integrations on this extraction                                                       |
| created_at                | Datetime     | When the extraction was created                                                              |
| updated_at                | Datetime     | When the extraction was last updated                                                         |

Each `file_sources` and `save_to_fields` entry is a field reference with the following parameters.

| Parameter   | Type   | Description                                                                   |
|-------------|--------|-------------------------------------------------------------------------------|
| id          | String | The human-readable key of the field                                           |
| internal_id | UUID   | The internal unique identifier of the field                                   |
| source      | Enum   | Whether this is a `field`, `hidden_field`, or `unknown`                       |
| type        | String | The field type (e.g. `file_upload`, `text_field`, `hidden`), or null if unknown |

Each `queries` entry contains the following parameters.

| Parameter            | Type         | Description                                                                                                                                    |
|----------------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| id                   | UUID         | The unique identifier of the query                                                                                                             |
| question_type        | Enum         | How the AI should extract data: `one_value`, `multiple_value`, `yes_no`, `page_number`, `cell_value`, `column_value`, `image_analysis`, `free_form`, `auto_detect` |
| entities             | Array        | The list of entity names to extract                                                                                                            |
| criteria             | String       | Instructions describing what to extract and how                                                                                                |
| data_validation_rules | String\[\]  | Rules the extracted value must satisfy (e.g. format or exclusion requirements)                                                                 |
| properties           | Object       | Additional AI service settings for this query                                                                                                  |
| save_to_fields       | Array`<Obj>` | Field references where extracted values are saved (same structure as `file_sources`)                                                           |
| run_email_mode       | Enum         | Whether to run the query on the email, document, or both: `email_only`, `email_document`, `document_only`                                      |
| created_at           | Datetime     | When the query was created                                                                                                                     |
| updated_at           | Datetime     | When the query was last updated                                                                                                                 |

Each `variants` entry contains the following parameters.

| Parameter       | Type         | Description                                                                           |
|-----------------|--------------|---------------------------------------------------------------------------------------|
| id              | UUID         | The unique identifier of the variant                                                  |
| name            | String       | The name of the variant                                                               |
| file_sources    | Array`<Obj>` | Variant-level file source overrides (same structure as top-level `file_sources`)      |
| query_overrides | Array`<Obj>` | Per-query overrides for this variant. Each entry has `query_id` (UUID) and `save_to_fields` (Array`<Obj>`) |
| created_at      | Datetime     | When the variant was created                                                          |
| updated_at      | Datetime     | When the variant was last updated                                                     |

Each `rules` entry contains the following parameters.

| Parameter     | Type     | Description                                       |
|---------------|----------|---------------------------------------------------|
| name          | String   | The name of the logic rule                        |
| description   | String   | A description of the rule                         |
| trigger_event | Enum     | The event that triggers the rule to run           |
| index         | Integer  | The execution order of the rule                   |
| metadata      | Object   | Additional metadata for the rule                  |
| code          | Object   | The rule code definition                          |
| enabled       | Boolean  | Whether the rule is active                        |
| valid         | Boolean  | Whether the rule configuration is valid           |
| mode          | Enum     | Whether defined via `code_editor` or no-code      |
| created_at    | Datetime | When the rule was created                         |
| updated_at    | Datetime | When the rule was last updated                    |

## List Extraction Runs

```python
import requests

url = "https://api.feathery.io/api/ai/run/batch/<extraction_id>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/ai/run/batch/<extraction_id>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/ai/run/batch/<extraction_id>/";
const headers = { Authorization: "Token <API KEY>" };
fetch(url, { headers })
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[{
  "id": "<Run Id>",
  "user_id": "<User Id>",
  "file_name": "document.pdf",
  "success": true,
  "approved": true,
  "approver": "reviewer@mail.com",
  "identity": "user@example.com",
  "inbound_message": null,
  "email_extracted_at": "2020-06-02T00:00:00Z",
  "document_extracted_at": "2020-06-03T00:00:00Z",
  "data": [{"field_internal_id":  "<FIELD ID>", "value": ""}],
  "created_at": "2020-06-01T00:00:00Z",
  "updated_at": "2020-06-04T00:00:00Z"
}]
```

List runs for a specific AI document extraction

### HTTP Request

`GET https://api.feathery.io/api/ai/run/batch/<EXTRACTION ID>/`

### Request Query Parameters

| Parameter  | Type                | Description                                                     |
|------------|---------------------|-----------------------------------------------------------------|
| start_time | Datetime (Optional) | Fetch runs that started after this start time                   |
| end_time   | Datetime (Optional) | Fetch runs that started before this end time                    |
| user_id    | String (Optional)    | Fetch runs that were triggered for a specific user / submission |

### Response Body

The response is an array of extraction run entries with the following parameters.

| Parameter             | Type                                      | Description                                                                                                            |
|-----------------------|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| id                    | String                                    | The unique ID of the extraction run                                                                                    |
| user_id               | String                                    | The unique ID of the user who the extraction run is associated with                                                    |
| file_name             | String                                    | The name of the document that was processed                                                                            |
| success               | Boolean                                   | If the run was successful                                                                                              |
| data                  | {field_internal_id: string; value: any}[] | A list of datapoints extracted during this run                                                                         |
| approved              | Boolean                                   | If the run required review and was approved                                                                            |
| approver              | Email                                     | The email of the account who approved the run                                                                          |
| identity              | String                                    | The email address of the user who triggered the extraction run. Empty string if not available                          |
| inbound_message       | JSON (Optional)                           | The content payload of the email or audio that triggered the extraction. Null if not triggered by an inbound message   |
| email_extracted_at    | Datetime (Optional)                       | If the inbox integration is turned on for this extraction, when the email associated with this run finished extracting |
| document_extracted_at | Datetime                                  | When the document associated with this run finished extracting                                                         |
| created_at            | Datetime                                  | When this extraction run was created                                                                                   |
| updated_at            | Datetime                                  | When this extraction run was last updated                                                                              |

# Computer Agents

Computer agents complete tasks in a real browser session. Define the agent's task, start URL, and browser policy in your Feathery dashboard, then trigger runs from your own systems with the API. Use `{{field_id}}` placeholders in the agent's task to substitute field values you pass in with each run. You must have computer agents enabled on your account.

## Trigger a Computer Agent Run
```python
import requests

url = "https://api.feathery.io/api/computer-agent/<agent_id>/run/";
headers = {"Authorization": "Token <API KEY>"}
data = {
    "fields": {"policy_number": "PN-1042", "loss_date": "2026-09-01"},
    "user_id": "<USER ID>"
}
result = requests.post(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/computer-agent/<agent_id>/run/" \
    -X POST \
    -d "{\"fields\": {\"policy_number\": \"PN-1042\", \"loss_date\": \"2026-09-01\"}, \"user_id\": \"<USER ID>\"}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/computer-agent/<agent_id>/run/";
const data = {
    fields: { policy_number: "PN-1042", loss_date: "2026-09-01" },
    user_id: "<USER ID>"
};
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "run_id": "<RUN ID>",
  "run_url": "https://app.feathery.io/computer-agents/<AGENT ID>/runs/<RUN ID>",
  "user_id": "<USER ID>"
}
```

Start a run of a computer agent. The field values you pass are stored on a
Feathery user / submission and substituted into the agent's task wherever it
uses `{{field_id}}` placeholders. Files the agent downloads are saved to the
submission when the agent is configured to save files to a field.

The run starts asynchronously. Poll the run to see its status and result.

### HTTP Request

`POST https://api.feathery.io/api/computer-agent/<agent_id>/run/`

### URL Parameters

| Parameter | Type   | Description                                                                  |
|-----------|--------|------------------------------------------------------------------------------|
| agent_id  | String | The ID of the computer agent to run, found on its Settings page in Feathery. |

### Request Body Parameters

| Parameter | Type              | Description                                                                                                                                                                     |
|-----------|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| fields    | Object (Optional) | A mapping from field IDs to values. Each field must exist in your account. Repeating fields take an array of values.                                                             |
| user_id   | String (Optional) | The ID of the Feathery user / submission to store the field values on and run the agent for. If the user does not exist, it is created. If omitted, a new user is created.     |

### Response Body

The response will be an object containing the following parameters.

| Parameter | Type   | Description                                                             |
|-----------|--------|-------------------------------------------------------------------------|
| run_id    | String | The unique ID of the run. Use it to retrieve the run's status and result. |
| run_url   | String | A link to review the run in your Feathery dashboard.                    |
| user_id   | String | The Feathery user / submission the run's field values are stored under. |

## List Computer Agent Runs
```python
import requests

url = "https://api.feathery.io/api/computer-agent/<agent_id>/run/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/computer-agent/<agent_id>/run/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/computer-agent/<agent_id>/run/";
const headers = { Authorization: "Token <API KEY>" };
fetch(url, { headers })
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "total_pages": 1,
  "current_page": 1,
  "results": [{
    "id": "<RUN ID>",
    "agent": "<AGENT ID>",
    "status": "succeeded",
    "result": {
      "status": "succeeded",
      "notes": "Filed claim for policy PN-1042",
      "confirmation_number": "CLM-88213",
      "field_mismatches": []
    },
    "error": "",
    "run_url": "https://app.feathery.io/computer-agents/<AGENT ID>/runs/<RUN ID>",
    "user_id": "<USER ID>",
    "data": {"policy_number": "PN-1042", "loss_date": "2026-09-01"},
    "file_values": {},
    "created_at": "2026-09-01T00:00:00Z",
    "started_at": "2026-09-01T00:00:03Z",
    "finished_at": "2026-09-01T00:01:12Z"
  }]
}
```

List a computer agent's runs, newest first.

### HTTP Request

`GET https://api.feathery.io/api/computer-agent/<agent_id>/run/`

### URL Parameters

| Parameter | Type   | Description                                       |
|-----------|--------|-----------------------------------------------------|
| agent_id  | String | The ID of the computer agent whose runs to list. |

### Response Body

The response is a paginated object. `results` holds the runs, each with the same
parameters as [Retrieve a Computer Agent Run](#retrieve-a-computer-agent-run).

| Parameter     | Type              | Description                                    |
|---------------|-------------------|--------------------------------------------------|
| count         | Integer           | The total number of runs for this agent        |
| next          | String (Optional) | A link to the next page of runs, if any        |
| previous      | String (Optional) | A link to the previous page of runs, if any    |
| total_pages   | Integer           | The total number of pages                      |
| current_page  | Integer           | The page this response represents              |
| results       | Object Array      | The runs on this page                          |

## Retrieve a Computer Agent Run
```python
import requests

url = "https://api.feathery.io/api/computer-agent/<agent_id>/run/<run_id>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/computer-agent/<agent_id>/run/<run_id>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/computer-agent/<agent_id>/run/<run_id>/";
const headers = { Authorization: "Token <API KEY>" };
fetch(url, { headers })
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "id": "<RUN ID>",
  "agent": "<AGENT ID>",
  "status": "succeeded",
  "result": {
    "status": "succeeded",
    "notes": "Filed claim for policy PN-1042",
    "confirmation_number": "CLM-88213",
    "field_mismatches": []
  },
  "error": "",
  "run_url": "https://app.feathery.io/computer-agents/<AGENT ID>/runs/<RUN ID>",
  "user_id": "<USER ID>",
  "data": {"policy_number": "PN-1042", "loss_date": "2026-09-01"},
  "file_values": {"claim_receipt": [{"url": "<FILE URL>", "path": "<FILE PATH>"}]},
  "created_at": "2026-09-01T00:00:00Z",
  "started_at": "2026-09-01T00:00:03Z",
  "finished_at": "2026-09-01T00:01:12Z"
}
```

Retrieve the status and result of a computer agent run, along with the data
stored on its user / submission. Poll this endpoint until `status` is
`succeeded`, `failed`, or `cancelled`.

### HTTP Request

`GET https://api.feathery.io/api/computer-agent/<agent_id>/run/<run_id>/`

### URL Parameters

| Parameter | Type   | Description                                                                  |
|-----------|--------|--------------------------------------------------------------------------------|
| agent_id  | String | The ID of the computer agent the run belongs to.                             |
| run_id    | String | The ID of the run, returned when the run was triggered.                      |

### Response Body

The response will be an object containing the following parameters.

| Parameter   | Type                | Description                                                                                                                                                       |
|-------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id          | String              | The unique ID of the run                                                                                                                                          |
| agent       | String              | The ID of the computer agent that ran                                                                                                                             |
| status      | String              | One of `pending`, `running`, `awaiting_approval`, `succeeded`, `failed`, or `cancelled`. `awaiting_approval` means the run is paused for a reviewer in Feathery. |
| result      | Object              | Set when the run finishes. Contains `status`, `notes`, an optional `confirmation_number`, and `field_mismatches`, a list of fields the agent could not enter as given. |
| error       | String              | Why the run failed. Empty string otherwise                                                                                                                        |
| run_url     | String              | A link to review the run in your Feathery dashboard                                                                                                               |
| user_id     | String (Optional)   | The Feathery user / submission the run is associated with. Null for scheduled runs                                                                                |
| data        | Object              | The field values stored on the run's user / submission, keyed by field ID                                                                                          |
| file_values | Object              | File fields on the run's user / submission, keyed by field ID, including files the agent saved                                                                    |
| created_at  | Datetime            | When the run was triggered                                                                                                                                        |
| started_at  | Datetime (Optional) | When the agent's browser session started. Null while the run is pending                                                                                          |
| finished_at | Datetime (Optional) | When the run finished. Null while the run is active                                                                                                               |

# Document Templates

## Fill or Sign a Document Template 

```python
import requests

url = "https://api.feathery.io/api/document/fill/";
headers = {"Authorization": "Token <API KEY>"}
data = {"document": <DOCUMENT ID>, "field_values": {<FIELD ID>: <FIELD VALUE>}, "signer_email": "signer@company.com"}
result = requests.post(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/document/fill/" \
    -X POST \
    -d "{'document': <DOCUMENT ID>, 'field_values': {<FIELD ID>: <FIELD VALUE>}, 'signer_email': 'signer@company.com'" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/document/fill/";
const data = {document: '<DOCUMENT ID>', field_values: {'<FIELD ID>': '<FIELD VALUE>'}, signer_email: 'signer@company.com'}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{"file_url": "URL TO FILE"}
```

Fill out and/or sign a document that you've 
uploaded and mapped in your Feathery account.

### HTTP Request

`POST https://api.feathery.io/api/document/fill/`

### Request Body Parameters

| Parameter    | Type              | Description                                                                     |
|--------------|-------------------|---------------------------------------------------------------------------------|
| document     | UUID String       | The ID of the document to fill                                                  |
| field_values | Object (optional) | A mapping of field ID to field value to fill the document                       |
| signer_email | String (optional) | The document will route to the specified email for signature after being filled |
| user_id      | String (Optional) | Associate an existing Feathery user with the generated document                 |
| hub_association | Object (Optional) | A [hub association object](#hub-association-object). The generated document is filed into that data hub record. If it's sent for signature, the signed copy becomes a new version of the same hub file once signing completes. |

### Response Body

The response will be an object containing the following parameters.

| Parameter | Type   | Description                        |
|-----------|--------|------------------------------------|
| file_url  | String | The URL to the filled out document |

An invalid `hub_association` returns a 400 before any document is generated.

## List Document Templates

```python
import requests

url = "https://api.feathery.io/api/document/template/?name=claims&tags=insurance;;claims&tags=renewal"
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/document/template/?name=claims&tags=insurance;;claims&tags=renewal" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/document/template/?name=claims&tags=insurance;;claims&tags=renewal";
const headers = { Authorization: "Token <API KEY>" };
const options = { headers };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[{
  "id": "<DOCUMENT ID>",
  "name": "invoice-template",
  "type": "pdf",
  "file": "https://link-to-template-file.com",
  "tags": ["claims", "insurance", "renewal"],
  "updated_at": "2020-06-03T00:00:00Z",
  "created_at": "2020-06-01T00:00:00Z"
}]
```

List document templates uploaded by your team.

### HTTP Request

`GET https://api.feathery.io/api/document/template/`

### Request Query Parameters

| Parameter | Type   | Description                                                                                 |
|-----------|--------|---------------------------------------------------------------------------------------------|
| name      | String (Optional) | Get a list of document templates whose names contain this value.                                 |
| tags      | String (Optional) | Tag filter. Use `;;` to match any tag in a set (OR operation). Use multiple `tags` to require multiple sets (AND operation). |

### Response Body

The response will be an array of objects containing the following parameters.

| Parameter  | Type              | Description                                                       |
|------------|-------------------|-------------------------------------------------------------------|
| id         | String            | Document ID                                                         |
| name       | String            | Document name                                                     |
| type       | String Enum       | Document type                                                         |
| file       | URL               | Document file url                                                    |
| tags       | String[]          | An array of document tags                                           |
| updated_at | Datetime          | When this document was last updated                               |
| created_at | Datetime          | When this document was created                                    |

## Bulk Upload Document Templates

```python
import requests

url = "https://api.feathery.io/api/document/template/"
headers = {"Authorization": "Token <API KEY>"}
files = [
    ("files", ("contract.pdf", open("contract.pdf", "rb"))),
    ("files", ("invoice.docx", open("invoice.docx", "rb"))),
]
data = {
    "metadata": '{"contract.pdf": {"name": "contract-template", "tags": ["legal", "sales"]}, "invoice.docx": {"name": "invoice-template", "tags": ["billing"]}}'
}
result = requests.post(url, files=files, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/document/template/" \
    -X POST \
    -H "Authorization: Token <API KEY>" \
    -F "files=@contract.pdf" \
    -F "files=@invoice.docx" \
    -F 'metadata={"contract.pdf": {"name": "contract-template", "tags": ["legal", "sales"]}, "invoice.docx": {"name": "invoice-template", "tags": ["billing"]}}'
```

```javascript
const url = "https://api.feathery.io/api/document/template/";
const formData = new FormData();
formData.append("files", contractFile);
formData.append("files", invoiceFile);
formData.append("metadata", JSON.stringify({
    "contract.pdf": { name: "contract-template", tags: ["legal", "sales"] },
    "invoice.docx": { name: "invoice-template", tags: ["billing"] }
}));
const headers = { Authorization: "Token <API KEY>" };
const options = { headers, method: "POST", body: formData };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[{
  "id": "<DOCUMENT ID>",
  "name": "contract-template",
  "type": "pdf",
  "file": "https://link-to-template-file.com",
  "tags": ["legal", "sales"],
  "updated_at": "2020-06-03T00:00:00Z",
  "created_at": "2020-06-03T00:00:00Z"
}, {
  "id": "<DOCUMENT ID>",
  "name": "invoice-template",
  "type": "docx",
  "file": "https://link-to-template-file.com",
  "tags": ["billing"],
  "updated_at": "2020-06-03T00:00:00Z",
  "created_at": "2020-06-03T00:00:00Z"
}]
```

Upload one or more document templates in bulk. Supported file types are `docx`, `idml`, `pdf`, `pptx`, and `xlsx`.

### HTTP Request

`POST https://api.feathery.io/api/document/template/`

<aside class="notice">
This endpoint uses <code>multipart/form-data</code> encoding, not JSON.
</aside>

### Request Body Parameters

| Parameter | Type              | Description                                                                                                                                     |
|-----------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| files     | File[] (Required) | The document files to upload.                                                                        |
| metadata  | JSON (Optional)   | A JSON object keyed by filename. Each value can contain `name` (String), `tags` (String[]), and `type` (String enum: docx, idml, pdf, pptx, xlsx). |

### Response Body

The response will be an array of objects containing the following parameters.

| Parameter  | Type              | Description                                                       |
|------------|-------------------|-------------------------------------------------------------------|
| id         | String            | Document ID                                                       |
| name       | String            | Document name (from metadata or original filename)                |
| type       | String Enum       | Document type                                                     |
| file       | URL               | Document file url                                                 |
| tags       | String[]          | An array of document tags                                         |
| updated_at | Datetime          | When this document was last updated                               |
| created_at | Datetime          | When this document was created                                    |

## List Document Envelopes

```python
import requests

url = "https://api.feathery.io/api/document/envelope/";
headers = {"Authorization": "Token <API KEY>"}
params = {"type": "document", "id": <DOCUMENT ID>}
result = requests.get(url, params=params, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/document/envelope/?type=document&id=<DOCUMENT ID>" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/document/envelope/?type=document&id=<DOCUMENT ID>";
const headers = { Authorization: "Token <API KEY>" };
const options = { headers };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[{
  "id": "<ENVELOPE ID>",
  "document": "<DOCUMENT ID>",
  "user": "<FEATHERY USER ID>",
  "signer": "signer@mail.com",
  "sender": "sender@mail.com",
  "file": "https://link-to-filled-file.com",
  "type": "pdf",
  "viewed": true,
  "signed": true,
  "tags": ["document-tag"],
  "created_at": "2020-06-03T00:00:00Z"
}]
```

List document envelopes that your users have filled out in Feathery.
You can find the envelopes corresponding to either a particular document template
or a particular submission.

### HTTP Request

`GET https://api.feathery.io/api/document/envelope/`

### Request Query Parameters

| Parameter | Type   | Description                                                                                 |
|-----------|--------|---------------------------------------------------------------------------------------------|
| type      | String | Either `document` or `user`, specifying how to look up envelopes of interest.               |
| id        | String | If method is `document`, this is the document ID. If method is `user`, this is the user ID. |

### Response Body

The response will be an array of objects containing the following parameters.

| Parameter  | Type              | Description                                                       |
|------------|-------------------|-------------------------------------------------------------------|
| id         | String            | The ID of the envelope                                            |
| document   | String (Optional) | The ID of the document template this envelope was generated from  |
| user       | String (Optional) | The ID of the Feathery user that filled out this envelope         |
| signer     | String (Optional) | The email of the envelope signer                                  |
| sender     | String (Optional) | The email of the envelope sender                                  |
| file       | URL               | The URL to the file associated with this envelope                 |
| type       | String Enum       | The type of document - `pdf`, `docx`, `xlsx`                      |
| viewed     | Boolean           | If envelope was routed for signature, if the signer has viewed it |
| signed     | Boolean           | If envelope was routed for signature, if the signer has signed it |
| tags       | String[]          | An array of tags that contain metadata about the envelope         |
| created_at | Datetime          | When this envelope was created                                    |

## Delete Document Envelope

```python
import requests

url = "https://api.feathery.io/api/document/envelope/<ENVELOPE ID>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.delete(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/document/envelope/<ENVELOPE ID>/" \
    -X DELETE \
    -H "Authorization: Token <API KEY>" 
```

```javascript
const url = "https://api.feathery.io/api/document/envelope/<ENVELOPE ID>/";
const headers = {
  Authorization: "Token <API KEY>",
};
const options = { headers, method: 'DELETE' };
fetch(url, options).then((response) => console.log(response.status))
```

Delete a specific Feathery document envelope.

### HTTP Request

`DELETE https://api.feathery.io/api/document/envelope/<ENVELOPE ID>/`

### URL Parameters

| Parameter   | Type | Description                       |
|-------------|------|-----------------------------------|
| envelope_id | UUID | The ID of the envelope to delete. |

# Forms

## Retrieve a Form Schema

```python
import requests

url = "https://api.feathery.io/api/form/my_form/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/my_form/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/form/my_form/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
            {
  "form_id": "aSdsa5",
  "form_name": "My Form",
  "form_internal_id": "asd1ba89-0dcc-42cd-839c-a12ce6668347",
  "steps": [
    {
      "id": "Step 1",
      "internal_id": "46d1ba89-0dcc-42cd-839c-a12ce6668347",
      "origin": true,
      "images": [],
      "progress_bars": [],
      "texts": [],
      "buttons": [],
      "fields": [
        {
          "id": "field_key",
          "internal_id": "46d1ba89-0dcc-42cd-839c-a12ce6668347",
          "icon_url": "",
          "placeholder": "",
          "tooltipText": "",
          "submit_trigger": "none",
          "metadata": {},
          "tags": {"category": "employment", "group": "work_history"},
          "display_text": "a",
          "format": "",
          "repeated": false,
          "repeat_trigger": "",
          "required": true,
          "type": "integer_field",
          "max_length": null,
          "min_length": null,
          "has_data": true
        }
      ],
      "previous_conditions": [],
      "next_conditions": [],
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-01T00:00:00Z"
    },
    {
      "id": "Step 2",
      "internal_id": "46d1ba89-0dcc-42cd-839c-a12ce6668347",
      "origin": false,
      "images": [],
      "videos": [],
      "progress_bars": [],
      "texts": [],
      "buttons": [],
      "fields": [],
      "previous_conditions": [],
      "next_conditions": [],
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-01T00:00:00Z"
    }
  ],
  "rules": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "Rule 1",
      "description": "Rule description",
      "trigger_event": "form_complete",
      "index": 0,
      "steps": [],
      "code": "code",
      "elements": [],
      "enabled": true,
      "valid": true,
      "mode": "code_editor",
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-01T00:00:00Z"
    }  
  ],
  "shared_codes": [
    {
      "id": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
      "name": "My Shared Code",
      "code": "var a = 1;",
      "valid": true,
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-01T00:00:00Z"
    }
  ],
  "integrations": [
    {
      "type": "webhook"
    },
    {
      "type": "email"
    }
  ]
  "translations": {
    "Heading": {
      "es": "Membrete",
      "fr": "Titre"
    },
    "Invalid Code": {
      "es": "Código no válido",
      "fr": "Code invalide"
    },
    "This is a required field": {
      "es": "Este es un campo obligatorio",
      "fr": "Ceci est un champ obligatoire"
    }
  }
}
```

Retrieve the schema of a form created in Feathery.

### HTTP Request

`GET https://api.feathery.io/api/form/<form_id>/`

### Response Body

The response will be an object containing the following parameters.

| Parameter        | Type       | Description                               |
|------------------|------------|-------------------------------------------|
| form_id          | String     | Your form's ID                            |
| form_name        | String     | Your form's name                          |
| form_internal_id | String     | Your form's internal Feathery ID          |
| steps            | Array`<Obj>` | An array of step objects                  |
| rules            | Array`<Obj>` | An array of rule objects                  |
| shared_codes     | Array`<Obj>` | An array of shared code objects           |
| integrations     | Array`<Obj>` | An array of integration objects that are active on the form |
| translations     | JSON       | A mapping of default text to translations |

Each `steps` object contains the following parameters.

| Parameter           | Type       | Description                                                      |
|---------------------|------------|------------------------------------------------------------------|
| id                  | String     | The ID of the step, unique to the form                           |
| internal_id         | UUID       | The internal ID of the step, globally unique                     |
| origin              | Boolean    | Is this the first step of the form                               |
| images              | Array`<Obj>` | Images on this step                                              |
| videos              | Array`<Obj>` | Videos on this step                                              |
| progress_bars       | Array`<Obj>` | Progress bars on this step                                       |
| texts               | Array`<Obj>` | Text elements on this step                                       |
| buttons             | Array`<Obj>` | Buttons on this step                                             |
| fields              | Array`<Obj>` | Fields on this step                                              |
| previous_conditions | Array`<Obj>` | Navigation rules that connect previous steps to the current step |
| next_conditions     | Array`<Obj>` | Navigation rules that connect the current step to next steps     |
| created_at          | Datetime   | When this step was created                                       |
| updated_at          | Datetime   | When this step was last updated                                  |

Each form element (images, videos, progress_bars, texts, buttons, fields) has a common `id` parameter that uniquely identifies it. 
Each element also contains a `hide_rules` parameter that stores any conditions that would trigger the element to be hidden on the form.

Each `rule` object contains the following parameters.

| Parameter     | Type     | Description                                                         |
|---------------|----------|---------------------------------------------------------------------|
| id            | UUID     | The unique identifier of the rule                                   |
| name          | String   | The user-friendly name of the rule                                  |
| description   | String   | Description of the rule                                             |
| trigger_event | Enum     | On what event the rule runs                                         |
| index         | Number   | The ordering of this rule when executing                            |
| steps         | Array    | A list of step IDs corresponding to the steps that the rule runs on |
| elements      | Array    | A list of element IDs that trigger the rule                         |
| enabled       | Boolean  | Is this rule runnable                                               |
| valid         | Boolean  | Is the rule configuration in a valid state                          |
| mode          | Enum     | Is the rule defined via the code editor or no-code logic            |
| created_at    | Datetime | When the rule was created                                           |
| updated_at    | Datetime | When the rule was last updated                                      |

Each `shared_code` object contains the following parameters.

| Parameter  | Type     | Description                                          |
|------------|----------|------------------------------------------------------|
| id         | UUID     | The unique identifier of the shared code snippet     |
| name       | String   | The name of the shared code snippet                  |
| code       | Object   | The shared code definition                           |
| valid      | Boolean  | Is the shared code in a valid state                  |
| created_at | Datetime | When the shared code was created                     |
| updated_at | Datetime | When the shared code was last updated                |

Each `integration` object contains the following parameters.

| Parameter     | Type     | Description                                                         |
|---------------|----------|---------------------------------------------------------------------|
| type          | String   | The type of the integration                                  |

## List Forms

```python
import requests

url = "https://api.feathery.io/api/form/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/form/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "id": "aSdsa5",
    "name": "My Form",
    "active": true,
    "created_at": "2020-06-01T00:00:00Z",
    "updated_at": "2020-06-01T00:00:00Z"
  }
]
```

List your Feathery forms

### HTTP Request

`GET https://api.feathery.io/api/form/`

### Request Query Parameters

| Parameter | Type              | Description                                                              |
|-----------|-------------------|--------------------------------------------------------------------------|
| tags      | String (Optional) | Only return forms that have all of these tags in a comma-separated list. |
| active    | Boolean (Optional) | Only return forms that are active or inactive. |

### Response Body

The response will be an array of objects containing the following parameters.

| Parameter   | Type            | Description                                                                          |
|-------------|-----------------|--------------------------------------------------------------------------------------|
| id          | String          | The form ID                                                                          |
| name        | String          | The form name                                                                        |
| active      | Boolean         | Is the form turned on                                                                |
| tags        | String[]        | The tags on your form                                                                |
| internal_id | UUID (Optional) | Feathery-specific identifier for the form. Returned only for white label workspaces. |
| created_at  | Datetime        | When this form was created                                                           |
| updated_at  | Datetime        | When this form was last updated                                                      |

## Create a Form

```python
import requests

url = "https://api.feathery.io/api/form/";
headers = {"Authorization": "Token <API KEY>"}
data = {
    "form_name": "My New Form",
    "template_form_id": "aaaaaa",
    "steps": [
        {
            "step_id": "name_of_new_step",
            "template_step_id": "step_to_copy",
            "origin": True,
            "fields": [
                {
                    "id": "field_to_change",
                    "field_id": "new_field_name"
                }
            ],
            "texts": [
                {
                    "id": "text_element_to_change",
                    "text": "New Text to replace copied text",
                }
            ],
            "buttons": [
                {
                    "id": "button_element_to_change",
                    "text": "New Button Text",
                }
            ],
            "images": [
                {
                    "id": "image_element_to_change",
                    "source_url": "https://new-image-to-replace-old.com",
                }
            ],
            "progress_bars": [
                {
                    "id": "name_of_progress_bar_to_change",
                    "progress": 10,
                }
            ],
        },
        {
            "step_id": "name_of_new_step_2",
            "template_step_id": "step_to_copy_2",
            "fields": [],
            "texts": [],
            "buttons": [],
            "images": [],
            "progress_bars": [],
        },
    ],
    "navigation_rules": [
        {
            "previous_step_id": "name_of_new_step",
            "next_step_id": "name_of_new_step_2",
            "trigger": "click",
            "element_type": "button",
            "element_id": "button_element_to_change",
            "rules": [
                {
                    "comparison": "equal",
                    "field_key": "",
                    "value": "",
                },
            ],
        },
    ],
}
result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/" \
    -X POST \
    -d "{
        'form_name': 'My New Form',
        'template_form_id': 'aaaaaa',
        'steps': [
            {
                'step_id': 'name_of_new_step',
                'template_step_id': 'step_to_copy',
                'origin': True,
                'fields': [
                    {
                        'id': 'field_to_change',
                        'field_id': 'new_field_name'
                    }
                ],
                'texts': [
                    {
                        'id': 'text_element_to_change',
                        'text': 'New Text to replace copied text',
                    }
                ],
                'buttons': [
                    {
                        'id': 'button_element_to_change',
                        'text': 'New Button Text',
                    }
                ],
                'images': [
                    {
                        'id': 'image_element_to_change',
                        'source_url': 'https://new-image-to-replace-old.com',
                    }
                ],
                'progress_bars': [
                    {
                        'id': 'name_of_progress_bar_to_change',
                        'progress': 10,
                    }
                ],
            },
            {
                'step_id': 'name_of_new_step_2',
                'template_step_id': 'step_to_copy_2',
                'fields': [],
                'texts': [],
                'buttons': [],
                'images': [],
                'progress_bars': [],
            },
        ],
        'navigation_rules': [
            {
                'previous_step_id': 'name_of_new_step',
                'next_step_id': 'name_of_new_step_2',
                'trigger': 'click',
                'element_type': 'button',
                'element_id': 'button_element_to_change',
                'rules': [
                    {
                        'comparison': 'equal',
                        'field_key': '',
                        'value': '",
                    },
                ],
            },
        ],
    }" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/";
const data = {
  "form_name": "My New Form",
  "template_form_id": "aaaaaa",
  "steps": [
    {
      "step_id": "name_of_new_step",
      "template_step_id": "step_to_copy",
      "origin": True,
      "fields": [
        {
          "id": "field_to_change",
          "field_id": "new_field_name"
        }
      ],
      "texts": [
        {
          "id": "text_element_to_change",
          "text": "New Text to replace copied text",
        }
      ],
      "buttons": [
        {
          "id": "button_element_to_change",
          "text": "New Button Text",
        }
      ],
      "images": [
        {
          "id": "image_element_to_change",
          "source_url": "https://new-image-to-replace-old.com",
        }
      ],
      "progress_bars": [
        {
          "id": "name_of_progress_bar_to_change",
          "progress": 10,
        }
      ],
    },
    {
      "step_id": "name_of_new_step_2",
      "template_step_id": "step_to_copy_2",
      "fields": [],
      "texts": [],
      "buttons": [],
      "images": [],
      "progress_bars": [],
    },
  ],
  "navigation_rules": [
    {
      "previous_step_id": "name_of_new_step",
      "next_step_id": "name_of_new_step_2",
      "trigger": "click",
      "element_type": "button",
      "element_id": "button_element_to_change",
      "rules": [
        {
          "comparison": "equal",
          "field_key": "",
          "value": "",
        },
      ],
    },
  ],
};
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command returns a 201 status on success

Create a form based off an existing template form. Any integrations on the template form will be copied over as well.

### HTTP Request

`POST https://api.feathery.io/api/form/`

### Body Parameters

| Parameter        | Type                  | Description                                                                                                        |
|------------------|-----------------------|--------------------------------------------------------------------------------------------------------------------|
| form_name        | String                | The name of the new form being created (must be unique)                                                            |
| template_form_id | String                | The ID of the template form to copy from                                                                           |
| steps            | Array<Obj>            | An array of steps to create                                                                                        |
| navigation_rules | Array<Obj>            | An array of navigation rule connecting steps to be created                                                         |
| logic_rules      | Array<Obj> (Optional) | An array of advanced logic rules to associate with the form                                                        |
| enabled          | Boolean (Optional)    | If the created form should be enabled or disabled. If not specified, will inherit the status of the template form. |

Each `steps` object contains the following parameters.
The form element arrays allow you to edit attributes from the elements in the copied step.
If nothing is specified, the elements on the step will be copied as they are.

| Parameter        | Type             | Description                                                                                                                   |
|------------------|------------------|-------------------------------------------------------------------------------------------------------------------------------|
| step_id          | String           | The ID of the new step to create, unique to the form                                                                          |
| template_step_id | Optional String  | The ID of the step to copy from the original form. If not specified, a step will be auto-created with a single column layout. |
| origin           | Optional Boolean | `true` if this step is the first of the form. Defaults to `false`                                                             |
| images           | Array<Obj>       | Image elements to edit on this step                                                                                           |
| videos           | Array<Obj>       | Video elements to edit on this step                                                                                           |
| progress_bars    | Array<Obj>       | Progress bar elements to edit on this step                                                                                    |
| texts            | Array<Obj>       | Text elements to edit on this step                                                                                            |
| buttons          | Array<Obj>       | Button elements to edit on this step                                                                                          |
| fields           | Array<Obj>       | Field elements to edit on this step                                                                                           |

Each `image` object contains the following parameters.

| Parameter  | Type            | Description                                                                                       |
|------------|-----------------|---------------------------------------------------------------------------------------------------|
| id         | String          | The ID of the image to edit. If `template_step_id` is specified, it must be from that step.       |
| source_url | String          | A new image URL                                                                                   |
| asset      | Optional String | The name of the image asset to inherit from. This asset must belong to the template form's theme. |

Each `video` object contains the following parameters.

| Parameter  | Type            | Description                                                                                       |
|------------|-----------------|---------------------------------------------------------------------------------------------------|
| id         | String          | The ID of the video to edit. If `template_step_id` is specified, it must be from that step.       |
| source_url | String          | A new video URL                                                                                   |
| asset      | Optional String | The name of the video asset to inherit from. This asset must belong to the template form's theme. |

Each `progress_bar` object contains the following parameters.

| Parameter | Type            | Description                                                                                              |
|-----------|-----------------|----------------------------------------------------------------------------------------------------------|
| id        | String          | The ID of the progress bar to edit. If `template_step_id` is specified, it must be from that step.       |
| progress  | Integer         | The percentage of progress to display between 0 and 100                                                  |
| asset     | Optional String | The name of the progress bar asset to inherit from. This asset must belong to the template form's theme. |

Each `text` object contains the following parameters.

| Parameter | Type            | Description                                                                                        |
|-----------|-----------------|----------------------------------------------------------------------------------------------------|
| id        | String          | The ID of the text element to edit. If `template_step_id` is specified, it must be from that step. |
| text      | String          | The new text to display                                                                            |
| asset     | Optional String | The name of the text asset to inherit from. This asset must belong to the template form's theme.   |

Each `button` object contains the following parameters.

| Parameter | Type            | Description                                                                                        |
|-----------|-----------------|----------------------------------------------------------------------------------------------------|
| id        | String          | The ID of the button to edit. If `template_step_id` is specified, it must be from that step.       |
| text      | String          | Text to display on the new button                                                                  |
| asset     | Optional String | The name of the button asset to inherit from. This asset must belong to the template form's theme. |

Each `field` object may contain the following parameters, depending on what type of field you are copying or changing.

| Parameter      | Type             | Description                                                                                                                                                                                                                |
|----------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id             | String           | The ID of the field to copy. If `template_step_id` is specified, it must be from that step.                                                                                                                                |
| field_id       | Optional String  | The ID to set for the field on the new step. If this ID references an existing field, it will automatically link to the field's properties and user data. If field_id isn't specified, it will be automatically generated. |
| type           | Optional String  | The new [field type](https://docs.feathery.io/platform/build-forms/elements/fields#example)                                                                                                                                |
| description    | Optional String  | The label / description of the field                                                                                                                                                                                       |
| required       | Optional Boolean | Does the user need to fill out this field before submitting the step? Defaults to `true`                                                                                                                                   |
| max_length     | Optional Integer | Maximum length of the field value                                                                                                                                                                                          |
| min_length     | Optional Integer | Minimum length of the field value                                                                                                                                                                                          |
| placeholder    | Optional String  | New placeholder text for the field                                                                                                                                                                                         |
| tooltipText    | Optional String  | New tooltip text for the field                                                                                                                                                                                             |
| submit_trigger | Optional String  | Does filling out the field trigger submission of the current step? Options are "auto" or "none"                                                                                                                            |
| metadata       | Optional Object  | Specifies field options and file types                                                                                                                                                                                     |
| asset          | Optional String  | The name of the field asset to inherit from. This asset must belong to the template form's theme.                                                                                                                          |

Below we specify which parameters apply to which field type. They are only required if you aren't linking from an existing field.

| Parameter                | [Field Types](https://docs.feathery.io/platform/components/fields/button-group#example)                                                         | Required |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| max_length, min_length   | text_field, text_area, integer_field, select, multiselect, email                                                                                | Optional |
| max_length               | pin_input                                                                                                                                       | Required |
| placeholder, toolTipText | dropdown, email, login, phone_number, gmap_line_1, gmap_line_2, gmap_city, gmap_state, gmap_zip, integer_field, ssn, text_field, text_area, url | Optional |
| submit_trigger           | button_group, file_upload, dropdown, gmap_state, pin_input, select, hex_color, login, phone_number, ssn                                         | Optional |
| metadata.other           | select, multiselect, dropdown                                                                                                                   | Required |
| metadata.options         | button_group, select, multiselect, dropdown                                                                                                     | Required |
| metadata.file_types      | file_upload                                                                                                                                     | Required |

Each `navigation_rules` object controls how the user navigates between 2 steps. 
For example, one navigation rule might specify that clicking the button `Next` on `Step 1` leads to `Step 2`.

Navigation rules contain the following parameters.

| Parameter        | Type        | Description                                                             |
|------------------|-------------|-------------------------------------------------------------------------|
| previous_step_id | String      | The step the user is coming from.                                       |
| next_step_id     | String      | The step the user is going to.                                          |
| trigger          | String Enum | How navigation is trigger - "click", "change", or "load"                |
| element_type     | String Enum | What type of element triggers navigation - "button", "field", or "text" |
| element_id       | String      | The ID of the element on the previous step that triggers navigation.    |
| rules            | Array<Obj>  | The conditions that must be fulfilled for navigation to occur           |

Each `navigation_rules` `rules` object contains the following parameters.

| Parameter  | Type   | Description                                                       |
|------------|--------|-------------------------------------------------------------------|
| comparison | String | Comparison - "equal", "not_equal"                                 |
| field_key  | String | The ID of the field whose value is being used for this comparison |
| value      | String | The value to compare the field value against                      |

Each `logic_rules` object contains the following parameters:

| Parameter     | Type                                                                                                       | Description                                                                                                    |
|---------------|------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| name          | String                                                                                                     | The name of the logic rule                                                                                     |
| code          | String                                                                                                     | The Javascript code to run in the logic rule                                                                   |
| trigger_event | 'change' &#124; 'load' &#124; 'form_complete' &#124; 'submit' &#124; 'error' &#124; 'view' &#124; 'action' | The event that triggers the logic rule to run                                                                  |
| steps         | String\[\] (Optional)                                                                                      | If `trigger_event` is 'submit' or 'load', the step IDs that will trigger the rule to run.                      |
| elements      | String\[\] (Optional)                                                                                      | If `trigger_event` is 'change', 'error', 'view', 'or 'action', the elements that will trigger the rule to run. |
| description   | String (Optional)                                                                                          | A description of the logic rule                                                                                |
| index         | Number (Optional) The execution order of the logic rule                                                    |                                                                                                                |

### Response Body

The response will be an object containing the following parameters.

| Parameter   | Type            | Description                                                                          |
|-------------|-----------------|--------------------------------------------------------------------------------------|
| id          | String          | The form ID                                                                          |
| name        | String          | The form name                                                                        |
| internal_id | UUID (Optional) | Feathery-specific identifier for the form. Returned only for white label workspaces. |

## Update a Form

```python
import requests

url = "https://api.feathery.io/api/form/<form_id>/";

data = {
  "enabled": False,
  "form_name": "New Name",
  "translations": {
    "hi": {
      "es": "hola", 
      "zh": "nihao"
    }
  },
  "integrations": [{
    "type": "webhook",
    "active": True,
    "metadata": {
      "webhook": "https://production.com",
      "test_webhook": "https://test.com",
      "trigger": "data_received",
      "headers": [{
        "name": "abc",
        "value": 123
      }]
    }
  }],
  "shared_codes": [{
    "name": "My Shared Code",
    "code": "var a = 1;"
  }],
  "fields": [{
    "id": "my_field",
    "tags": {"category": "employment", "group": "work_history"}
  }]
}

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.patch(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/<form_id>/" \
    -X PATCH \
    -d "{
          'enabled': false,
          'form_name': 'New Name',
          'translations': {
            'hi': {
              'es': 'hola',
              'zh': 'nihao'
            }
          },
          'integrations': [{
            'type': 'webhook',
            'active': True,
            'metadata': {
              'webhook': 'https://production.com',
              'test_webhook': 'https://test.com',
              'trigger': 'data_received',
              'headers': [{
                'name': 'abc',
                'value': 123
              }]
            }
          }],
          'shared_codes': [{
            'name': 'My Shared Code',
            'code': 'var a = 1;'
          }],
          'fields': [{
            'id': 'my_field',
            'tags': {'category': 'employment', 'group': 'work_history'}
          }]
        }" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/<form_id>/";
const data = {
  "enabled": false,
  "form_name": "New Name",
  "translations": {
    "hi": {
      "es": "hola", 
      "zh": "nihao"
    }
  },
  "integrations": [{
    "type": "webhook",
    "active": true,
    "metadata": {
      "webhook": "https://production.com",
      "test_webhook": "https://test.com",
      "trigger": "data_received",
      "headers": [{
        "name": "abc",
        "value": 123
      }]
    }
  }],
  "shared_codes": [{
    "name": "My Shared Code",
    "code": "var a = 1;"
  }],
  "fields": [{
    "id": "my_field",
    "tags": {"category": "employment", "group": "work_history"}
  }]
}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'PATCH',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "enabled": false,
  "form_name": "New Name",
  "rules": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "name": "Rule 1",
      "description": "",
      "trigger_event": "form_complete",
      "index": 0,
      "steps": [],
      "code": {},
      "elements": [],
      "enabled": true,
      "valid": true,
      "mode": "code_editor",
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-01T00:00:00Z"
    }
  ],
  "shared_codes": [
    {
      "id": "b2c3d4e5-f6a7-8901-bcde-f23456789012",
      "name": "My Shared Code",
      "code": "var a = 1;",
      "valid": true,
      "created_at": "2020-06-01T00:00:00Z",
      "updated_at": "2020-06-01T00:00:00Z"
    }
  ]
}
```

Update a form's properties, including its status.

### HTTP Request

`PATCH https://api.feathery.io/api/form/<form_id>/`

### Request Body Parameters

| Parameter    | Type    | Description                                    |
|--------------|---------|------------------------------------------------|
| enabled      | Boolean (Optional) | Whether the form should be enabled or disabled |
| form_name    | String (Optional) | The new name to set for the form               |
| translations | JSON (Optional)   | A mapping of default text to translations      |
| integrations | Array`<Obj>` (Optional) | An array of integrations that have been created in this form (currently only webhook supported) |
| logic_rules  | Array`<Obj>` (Optional) | The full set of logic rules for this form. If specified, replaces all existing rules. Rules with an `id` are updated; rules without an `id` are created; any existing rules not included are deleted. |
| shared_codes | Array`<Obj>` (Optional) | The full set of shared code snippets for this form. If specified, replaces all existing shared code. Snippets with an `id` are updated; snippets without an `id` are created; any existing snippets not included are deleted. |
| fields       | Array`<Obj>` (Optional) | Field-level `tags` updates. Each object sets the tags on one form field, identified by its field ID. Only the listed fields are affected. |

### Integration Objects

| Integration    | Parameter   | Type   | Value                                    |
|--------------|---------|----------|--------------------------------------|
| Webhook      | type    | string | webhook
|              | active (Optional)   | boolean | `true` OR `false`
|              | metadata    | Object | {"webhook": `<url>`, "test_webhook (optional)": `<url>`, "trigger (optional)": "data_received" OR "form_completion", "headers (optional)": [{"key":`<any>`, "value":`<any>`}]}

### Logic Rule Objects

Each `logic_rules` object contains the following parameters:

| Parameter     | Type                                                                                                       | Description                                                                                                     |
|---------------|------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| id            | UUID (Optional)                                                                                            | The ID of an existing rule to update. Omit to create a new rule.                                               |
| name          | String                                                                                                     | The name of the logic rule                                                                                      |
| code          | Object                                                                                                     | The logic rule code definition                                                                                  |
| trigger_event | 'change' &#124; 'load' &#124; 'form_complete' &#124; 'submit' &#124; 'error' &#124; 'view' &#124; 'action' | The event that triggers the logic rule to run                                                                   |
| steps         | String\[\] (Optional)                                                                                      | If `trigger_event` is 'submit' or 'load', the step IDs that will trigger the rule to run.                       |
| elements      | String\[\] (Optional)                                                                                      | If `trigger_event` is 'change', 'error', 'view', or 'action', the elements that will trigger the rule to run.  |
| description   | String (Optional)                                                                                          | A description of the logic rule                                                                                 |
| index         | Number (Optional)                                                                                          | The execution order of the logic rule                                                                           |

### Shared Code Objects

Each `shared_codes` object contains the following parameters:

| Parameter | Type            | Description                                                          |
|-----------|-----------------|---------------------------------------------------------------------|
| id        | UUID (Optional) | The ID of an existing shared code snippet to update. Omit to create a new snippet. |
| name      | String          | The name of the shared code snippet, unique within the form         |
| code      | Object          | The shared code definition                                          |

### Field Objects

Each `fields` object sets the `tags` on a single form field, identified by its field ID.

| Parameter | Type   | Description                                                                 |
|-----------|--------|-----------------------------------------------------------------------------|
| id        | String | The field ID of the form field to update                                    |
| tags      | Object | An object mapping string keys to string values. Replaces the field's existing tags. Max 10KB. |

<aside class="notice">
Please note that setting the translations parameter will override any existing translations
</aside>

### Response Body

The response will be an object containing the following parameters.

| Parameter | Type         | Description                             |
|-----------|--------------|-----------------------------------------|
| enabled   | Boolean      | Whether the form is enabled or disabled |
| form_name | String       | The name of the form                    |
| rules     | Array`<Obj>` | The current set of logic rules on the form (same structure as the GET response `rules` array, including `id`) |
| shared_codes | Array`<Obj>` | The current set of shared code snippets on the form, each containing `id`, `name`, `code`, `valid`, `created_at`, and `updated_at` |

## Delete a Form

```python
import requests

url = "https://api.feathery.io/api/form/<form_id>/";
data = {"confirm_delete": True}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.delete(url, json=data, headers=headers)
print(result.status_code)
```

```shell
curl "https://api.feathery.io/api/form/<form_id>/" \
    -X DELETE \
    -d "{'confirm_delete': true}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/<form_id>/";
const data = {"confirm_delete": true}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = { 
  headers,
  method: 'DELETE',
  body: JSON.stringify(data)
};
fetch(url, options).then((response) => console.log(response.status))
```

> The above command does not return a response body

Delete a specific form.

### HTTP Request

`DELETE https://api.feathery.io/api/form/<form_id>/`

### URL Parameters

| Parameter | Description                  |
|-----------|------------------------------|
| form_id   | The ID of the form to delete |

### Request Body Parameters

| Parameter      | Type    | Description                    |
|----------------|---------|--------------------------------|
| confirm_delete | boolean | Set to true to delete the form |

## Copy a Form

```python
import requests

url = "https://api.feathery.io/api/form/copy/";

data = {"form_name": "Copied Form", "copy_form_id": "AAAAAA"}

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/copy/" \
    -X PATCH \
    -d "{'form_name': 'Copied Form', 'copy_form_id': 'AAAAAA'}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/copy/";
const data = {form_name: 'Copied Form', copy_form_id: 'AAAAAA'}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "id": "aSdsa5",
  "name": "My Form",
  "active": true,
  "created_at": "2020-06-01T00:00:00Z",
  "updated_at": "2020-06-01T00:00:00Z"
}
```

Duplicate a form in your account.

### HTTP Request

`POST https://api.feathery.io/api/form/copy/`

### Request Body Parameters

| Parameter    | Type   | Description                     |
|--------------|--------|---------------------------------|
| form_name    | String | The name of your new form       |
| copy_form_id | String | The ID of the form to be copied |

### Response Body
| Parameter   | Type            | Description                                                                          |
|-------------|-----------------|--------------------------------------------------------------------------------------|
| id          | String          | The form ID                                                                          |
| name        | String          | The form name                                                                        |
| active      | Boolean         | Is the form turned on                                                                |
| tags        | String[]        | The tags on your form                                                                |
| internal_id | UUID (Optional) | Feathery-specific identifier for the form. Returned only for white label workspaces. |
| created_at  | Datetime        | When this form was created                                                           |
| updated_at  | Datetime        | When this form was last updated                                                      |

## Create or Update Form Submissions

```python
import requests

url = "https://api.feathery.io/api/form/submission/";

# Using field ID or internal ID
data = {
  "fields": {
    "age": 21
  },
  "user_id": "alice_smith_submission",
  "forms": [
    "My Form"
  ],
  "complete": True,
  "documents": [
    {
      "id": "doc_id",
      "output_location": {
        "sheet": "sht1",
        "cell": "D7"
      }
    }
  ]
}

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/submission/" \
    -X POST \
    -d "{
        'fields': {
          'age': 21
        },
        'user_id': 'alice_smith_submission',
        'forms': [
          'My Form'
        ],
        'complete': true,
        'documents': [
          {
            'id': 'doc_id',
            'output_location': {
              'sheet': 'sht1',
              'cell': 'D7'
            }
          }
        ]
      }" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/submission/";
const data = {
  "fields": {
    "age": 21
  },
  "user_id": "alice_smith_submission",
  "forms": [
    "My Form"
  ],
  "complete": true,
  "documents": [
    {
      "id": "doc_id",
      "output_location": {
        "sheet": "sht1",
        "cell": "D7"
      }
    }
  ]
}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "fields": {"age": 21},
  "user_id": "alice_smith_submission",
  "forms": ["My Form"],
  "complete": true,
  "documents": [
    {
      "id": "doc_id",
      "file": "file.xlsx",
      "output_location": {
          "sheet": "sht1",
          "cell": "D7"
      },
      "output_value": 3
    }
  ],
}
```

Set field values for a user and initialize form submissions

### HTTP Request

`POST https://api.feathery.io/api/form/submission/`

### Request Body Parameters

| Parameter | Type                                                                                                                | Description                                                                                                                                                                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fields    | Object                                                                                                              | A mapping from field identifier (ID or Internal ID) to associated field values to create. For a signature field, pass `{"file": <base64 string>, "name": <file name>}`                                                                                    |
| user_id   | Optional String                                                                                                     | A new or existing user ID. If not provided, a random ID will be generated and returned.                                                                                                                                                                   |
| forms     | Optional String[]                                                                                                   | An array of form IDs to initialize submissions for                                                                                                                                                                                                        |
| complete  | Optional Boolean                                                                                                    | If this submission is complete or incomplete. If the submission already exists and this flag is not specified, the completion status will not be changed.                                                                                                 |
| documents | Optional {"id": <document ID>, "output_location" (Optional): {"sheet": <sheet name>, "cell": <cell coordinates>}}[] | An array of objects containing document IDs and optionally output_location for excel documents which specifies the sheet and cell coordinates to return the value from. The documents will be generated and values from output_locations will be returned |

### Response Body

| Parameter | Type              | Description                                                                                                                                         |
| --------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| fields    | Object            | Same as request body                                                                                                                                |
| user_id   | Optional String   | Same as request body                                                                                                                                |
| forms     | Optional String[] | Same as request body                                                                                                                                |
| complete  | Optional Boolean  | Same as request body                                                                                                                                |
| documents | Optional {"id": <document id>, "file": <file url>, "output_location": <Same as request body>, "output_value": <value from output_location if specified>}[] |          |

## List Form Submissions

```python
import requests

url = "https://api.feathery.io/api/form/submission/";
headers = {"Authorization": "Token <API KEY>"}
data = {"form_id": "abcdef"}
result = requests.get(url, params=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/submission/?form_id=abcdef" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/form/submission/?form_id=abcdef";
const headers = { Authorization: "Token <API KEY>" };
fetch(url, { headers })
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "count": 2,
  "next": "https://api.feathery.io/...",
  "previous": null,
  "total_pages": 2,
  "current_page": 1,
  "results": [{
    "values": [
      {
        "id": "TestField",
        "type": "text_field",
        "created_at": "2024-10-28T07:56:09.391398Z",
        "updated_at": "2024-10-28T16:39:32.577794Z",
        "value": "Test Value",
        "value_created_at": "2024-10-29T18:12:05Z",
        "value_updated_at": "2024-10-30T02:07:32Z",
        "hidden": false,
        "display_text": "",
        "internal_id": "ef5ed054-73de-4463-ba61-82c36aca5afc"
      }
    ],
      "user_id": "131e7132-dg6d-4a8c-9d70-cgd493c2a368",
      "submission_start": "2024-10-30T02:07:32Z",
      "last_submitted": "2024-10-30T02:07:32Z",
      "collaborators": [
        {
          "id": "4102d694-615b-4620-b6a1-0d528d319e19",
          "status": "In Progress",
          "invited_emails": [],
          "invited_user_groups": ["Cyber Underwriters"],
          "invited_at": "2026-08-14T09:27:39Z",
          "first_viewed": "2026-08-14T09:47:44Z",
          "first_viewed_by": "adam.an@gmail.com",
          "last_viewed": "2026-08-14T09:47:51Z",
          "completed_at": null,
          "completed_by": null
        }
      ]
  }]
}
```

List submission data for a particular form

### HTTP Request

`GET https://api.feathery.io/api/form/submission/?form_id=<FORM ID>`

### Request Query Parameters

| Parameter       | Type                                        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|-----------------|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| form_id         | String                                      | The ID of the Form to get data for.                                                                                                                                                                                                                                                                                                                                                                                                                |
| user_id         | String (Optional)                           | If specified, only return submissions for the user with this ID.                                                                                                                                                                                                                                                                                                                                                                                   |
| start_time      | Datetime (Optional)                         | Limit submissions to after this update time                                                                                                                                                                                                                                                                                                                                                                                                        |
| end_time        | Datetime (Optional)                         | Limit submissions to before this update time                                                                                                                                                                                                                                                                                                                                                                                                       |
| created_after   | Datetime (Optional)                         | Limit submissions to after this creation time                                                                                                                                                                                                                                                                                                                                                                                                      |
| created_before  | Datetime (Optional)                         | Limit submissions to before this creation time                                                                                                                                                                                                                                                                                                                                                                                                     |
| count           | Number (Optional)                           | Limit the number of returned submissions to the specified number (sorted by either last submission time or similarity if fuzzy search is leveraged).                                                                                                                                                                                                                                                                                               |
| completed       | Boolean (Optional)                          | If specified, only fetch submissions that are either completed or incomplete                                                                                                                                                                                                                                                                                                                                                                       |
| field_search    | {field_id: string; value: any}[] (Optional) | Fetch submissions with specific field values. Pass in a stringified array of objects, where each object specifies the field ID and the value to matched against.                                                                                                                                                                                                                                                                                   |
| fuzzy_search    | JSON (Optional)                             | Fuzzy search allows you to fetch submissions whose field values are similar to search terms that you pass in. To leverage fuzzy search, pass in a stringified JSON object of the format described below. Fuzzy search is implemented via a trigram similarity score. Returned results will be sorted by similarity. There is a delay of a few seconds between when a field value is updated and when it is available to be fuzzy searched against. |
| fields          | String (Optional)                           | Comma-separated list of field IDs. If specified, limit returned data to the specified field IDs.                                                                                                                                                                                                                                                                                                                                                   |
| no_field_values | Boolean (Optional)                          | Don't return field data. If this is enabled, you may fetch more records and the endpoint is more performant.                                                                                                                                                                                                                                                                                                                                       |
| sort            | String (Optional)                           | If "layout", the returned field values will be sorted in the way fields are laid out in the form. Otherwise, values will be sorted by field ID alphabetically.                                                                                                                                                                                                                                                                                     |
| page_size       | Number (Optional)                           | By default the API pagination returns 500 results in each page. You can specify a different page size using this parameter up to a maximum of 1000.                                                                                                                                                                                                                                                                                                |
| use_cache       | Boolean (Optional)                          | If true, results are obtained from a cached source which reduces response time but the data might not reflect the live results and could be a few minutes old. Cached results don't include `value_created_at` or `value_updated_at`.                                                                                                                                                                                                               |

### Fuzzy Search Parameters
| Parameter  | Type                                                  | Description                                                                                                                                                                                                                                 |
|------------|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| threshold  | Number                                                | A number between 0 and 1. Only submissions with a score higher than the threshold will be returned.                                                                                                                                         |
| parameters | { field_id: string; term: string; weight: number; }[] | Each parameter specifies a field whose value will be compared against the included term. The weight is a number between 0 and 1 describing the importance of this parameter to the final score. The sum of all parameter weights must be 1. |

### Response Body
| Parameter    | Type        | Description                                                                                                   |
|--------------|-------------|---------------------------------------------------------------------------------------------------------------|
| count        | Number      | Total number of submission entries that can be returned across all pages.                                     |
| next         | URL or null | A URL to the next page of results (if available) or null.                                                     |
| previous     | URL or null | A URL to the previous page of results (if available) or null.                                                 |
| total_pages  | Number      | Total number of pages to get all of the data.                                                                 |
| current_page | Number      | The current page number out of all the total pages.                                                           |
| results      | Array       | An array of submission entries. The similarity score will be returned as well if fuzzy search is implemented. |

### Submission Values

Each submission entry contains a `values` array of the user's field data, where each entry has the following parameters.

| Parameter        | Type                   | Description                                                                                                                                     |
|------------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| id               | String                 | Your unique field ID                                                                                                                            |
| internal_id      | String                 | Feathery-internal identifier of the field. Always static                                                                                        |
| hidden           | Boolean                | If true, this is a hidden field. Otherwise, it's a form field.                                                                                  |
| type             | String Enum (Optional) | The [form field type](https://docs.feathery.io/platform/build-forms/elements/fields#example).                                                 |
| display_text     | String (Optional)      | Human-friendly text to display for this field                                                                                                   |
| value            | Polymorphic (Optional) | The user's submitted value for this field                                                                                                       |
| created_at       | Datetime               | When this field was created                                                                                                                     |
| updated_at       | Datetime               | When this field was last updated                                                                                                                |
| value_created_at | Datetime or Array      | When the user's value for this field was first submitted. For repeated and file fields, an array of datetimes aligned with the `value` array.    |
| value_updated_at | Datetime or Array      | When the user's value for this field was last updated. For repeated and file fields, an array of datetimes aligned with the `value` array.       |

### Collaborators

Each submission entry also contains a `collaborators` array, giving you a submission's collaborator activity without a separate task lookup. This array is `[]` when the submission has no collaborators.

Each entry in `collaborators` has the following parameters.

| Parameter            | Type              | Description                                                                                                                                                    |
|----------------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id                   | String            | The CollaboratorRole ID. Identifies this specific collaborator assignment/task.                                                                              |
| status               | String            | Derived task status: `Ready`, `In Progress`, `Completed`, `Inactive`, or an org-defined custom status.                                                       |
| invited_emails       | Array of Strings  | Individual collaborator emails invited directly (not through a group).                                                                                       |
| invited_user_groups  | Array of Strings  | Names of any user groups invited to this role.                                                                                                               |
| invited_at           | Datetime          | When this collaborator role was invited.                                                                                                                     |
| first_viewed         | Datetime or null  | Timestamp the role was first opened.                                                                                                                         |
| first_viewed_by      | String or null    | Email of the specific person who first opened it. Resolved even when invited via a group, so you can tell which group member actually acted on it.          |
| last_viewed          | Datetime or null  | Timestamp of the most recent view.                                                                                                                           |
| completed_at         | Datetime or null  | When the role was completed. `null` if not yet completed.                                                                                                    |
| completed_by         | String or null    | Email of whoever completed it. `null` if not yet completed.                                                                                                  |

For example, the following entry shows a role invited to a group, but resolves the actual person (`adam.an@gmail.com`) who opened it — it has not yet been completed.

```json
{
    "id": "4102d694-615b-4620-b6a1-0d528d319e19",
    "status": "In Progress",
    "invited_emails": [],
    "invited_user_groups": ["Cyber Underwriters"],
    "invited_at": "2026-08-14T09:27:39Z",
    "first_viewed": "2026-08-14T09:47:44Z",
    "first_viewed_by": "adam.an@gmail.com",
    "last_viewed": "2026-08-14T09:47:51Z",
    "completed_at": null,
    "completed_by": null
}
```

The same `collaborators` array is also included on:

- `GET /api/user/`
- `GET /api/form/submission/batch/<form_id>/` (deprecated, but still supported)

## Export Form Submission PDF

```python
import requests

url = "https://api.feathery.io/api/form/submission/pdf/";
data = {"form_id": "abcdef", "user_id": "alice_smith_submission"}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/submission/pdf/" \
    -X POST \
    -d "{'form_id': 'abcdef', 'user_id': 'alice_smith_submission'}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/submission/pdf/";
const data = {"form_id": "abcdef", "user_id": "alice_smith_submission"}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> Response if user_id specified:

```json
{"pdf_url": "<PDF URL>"}
```

> Response if date range specified:

```json
{
  "results": [
    {
      "user_id": "<User ID>",
      "pdf_url": "<PDF URL>"
    }
  ],
  "submission_count": "<total submissions with the filters applied>"
}
```

Create a PDF export for a specific form submission by providing `user_id`, or export PDFs in bulk for multiple submissions by providing a date range filter instead. The returned URL(s) point to the generated PDF(s), with a few caveats:

* The PDF may not be immediately available. If there is just one submission, we recommend polling the URL up to 5 times, once per second, to ensure availability. If there are more submissions, it will take longer for the pdfs further down the list of returned results. Alternatively, provide a `webhook` URL to be notified once each PDF is ready instead of polling.
* Once a given submission is completed, the exported PDF will no longer be updated for it even if requested multiple times.

### HTTP Request

`POST https://api.feathery.io/api/form/submission/pdf/`

### Request Body Parameters

You must provide either `user_id` (single export) **or** a date range (`start_time` + `end_time`, or `created_after` + `created_before`) for bulk export.

| Parameter      | Type     | Description                                                                                        |
|----------------|----------|----------------------------------------------------------------------------------------------------|
| form_id        | String (Required) | The unique ID of the form whose submission(s) you want to export.                         |
| user_id        | String (Optional) | The unique ID of a specific Feathery user/submission to export. Mutually exclusive with date range filters. |
| start_time     | Datetime (Optional) | Export submissions last submitted at or after this time. Pair with `end_time`.          |
| end_time       | Datetime (Optional) | Export submissions last submitted at or before this time. Pair with `start_time`.       |
| created_after  | Datetime (Optional) | Export submissions created at or after this time. Pair with `created_before`.           |
| created_before | Datetime (Optional) | Export submissions created at or before this time. Pair with `created_after`.           |
| completed      | Boolean (Optional)  | Filter bulk exports to only completed (`true`) or incomplete (`false`) submissions.     |
| webhook        | URL (Optional) | Callback URL. Once a submission's PDF has finished generating (or fails to generate), Feathery will `POST` a notification to this URL instead of you needing to poll `pdf_url`. |

If `webhook` is provided, Feathery sends one `POST` request per submission once its PDF is ready:

`{"status": "complete", "form_id": "abcdef", "user_id": "alice_smith_submission", "pdf_url": "<PDF URL>"}`

If PDF generation fails for a submission, Feathery instead sends:

`{"status": "error", "form_id": "abcdef", "user_id": "alice_smith_submission"}`

If the submission had no data to render, there is no file to download and Feathery sends:

`{"status": "empty", "form_id": "abcdef", "user_id": "alice_smith_submission"}`

### Response Body

**Single export** (when `user_id` is provided):

| Parameter | Type | Description                                                                                   |
|-----------|------|-----------------------------------------------------------------------------------------------|
| pdf_url   | URL  | A URL where the PDF export can be downloaded from. The file may not be immediately available. `null` if the submission has no data yet, since there would be nothing to export. |

**Bulk export** (when a date range is provided):

| Parameter        | Type     | Description                                                               |
|------------------|----------|---------------------------------------------------------------------------|
| results          | Object[] | An array of objects, each with `user_id` (String) and `pdf_url` (URL). The files may not be immediately available. `pdf_url` is `null` for submissions with no data yet, since there would be nothing to export. |
| submission_count | Integer  | The total number of submissions that exist with the specified filters applied.                  |

## Create a One-Time Link

```python
import requests

url = "https://api.feathery.io/api/form/one-time-link/";

data = {
  "form": "My Form",
  "user_id": "alice_smith_submission",
  "fields": {
    "client_name": "Acme"
  },
  "expires_in": 604800,
  "single_use": True
}

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.post(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/one-time-link/" \
    -X POST \
    -d '{
        "form": "My Form",
        "user_id": "alice_smith_submission",
        "fields": {
          "client_name": "Acme"
        },
        "expires_in": 604800,
        "single_use": true
      }' \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/one-time-link/";
const data = {
  "form": "My Form",
  "user_id": "alice_smith_submission",
  "fields": {
    "client_name": "Acme"
  },
  "expires_in": 604800,
  "single_use": true
}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "id": "0f8c1e2a-1b3d-4a5e-9c77-2f6b0d4e8a11",
  "url": "https://form.feathery.io/to/my-form/?_lt=<TOKEN>",
  "token": "<TOKEN>",
  "user_id": "alice_smith_submission",
  "collaborator_id": null,
  "expires_at": "2026-09-29T17:04:22.118000Z",
  "single_use": true,
  "status": "active",
  "redeemed_at": null,
  "revoked_at": null
}
```

Create a one-time link that opens one specific submission of one form. A one-time link may expire after a set time, work on a single device only, or both.

A link that only expires, created with `single_use` set to `false`, is still a one-time link as far as this API is concerned. The name covers both controls, and `single_use` is what restricts a link to one device.

A request that leaves out the expiry gets the form's link expiry, which is 7 days unless the form sets another length, and a request that leaves out `single_use` gets a single-use link. Anything you send explicitly wins, and that includes `null`: sending `expires_at: null` or `expires_in: null` asks for a link that never expires, overriding the form's link expiry.

The link is returned as a ready-to-send `url`. Distribute it however you like, for example from a form rule that emails it to the next person in a workflow.

<aside class="notice">
The <code>token</code> and the <code>url</code> that contains it are only returned by this endpoint. Listing or revoking a link never returns them again, so store the <code>url</code> when you create it.
</aside>

Creating a link also creates the submission it opens, so you can prefill that submission with `fields` before anyone follows the link. From then on, the submission can only be opened through a one-time link, not through its plain `?_id=` URL.

### HTTP Request

`POST https://api.feathery.io/api/form/one-time-link/`

### Request Body Parameters

| Parameter          | Type                | Description                                                                                                                                                       |
|--------------------|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| form               | String (Required)   | The ID, slug, or name of the form the link opens.                                                                                                                  |
| user_id            | Optional String     | A new or existing user ID. If not provided, a random ID is generated and returned. An existing user ID reuses that submission instead of starting a new one, except with `collaborator_email`, which needs a new user ID. |
| fields             | Optional Object     | A mapping from field identifier (ID or Internal ID) to the value to prefill on the submission. Prefilled values do not trigger field change rules or integrations. |
| expires_in         | Optional Integer    | Seconds from now until the link expires. At most 10 years. Cannot be sent together with `expires_at` unless both are `null`. Send `null` for a link that never expires, overriding the form's default expiry. If the parameter is omitted entirely, the form's link expiry applies, which is 7 days unless the form sets another length. |
| expires_at         | Optional Datetime   | ISO 8601 timestamp when the link expires. Must be in the future and at most 10 years from now. Cannot be sent together with `expires_in` unless both are `null`. Send `null` for a link that never expires. If the parameter is omitted entirely, the form's link expiry applies the same way as `expires_in`. |
| single_use         | Optional Boolean    | A single-use link binds to the first device that opens it, and is refused everywhere else. Defaults to `true`. Send `false` for a link that can be reopened on any device until it expires. |
| collaborator_email | Optional String     | The collaborator the link is for. Only supported on collaborative forms, and required when the form accepts collaborative submissions only.                        |

If neither `expires_in` nor `expires_at` is provided, the link expires after the form's link expiry. Naming either parameter, even as `null`, decides the expiry yourself.

### Response Body

| Parameter       | Type               | Description                                                                                                       |
|-----------------|--------------------|---------------------------------------------------------------------------------------------------------------------|
| id              | UUID               | The ID of the link, used to revoke it.                                                                             |
| url             | String             | The link to send to your recipient. `null` if the form has no published URL in this mode (Live/Test).                          |
| token           | String             | The credential embedded in `url`. Returned only here.                                                              |
| user_id         | String             | The ID of the submission the link opens.                                                                           |
| collaborator_id | UUID               | The collaborator the link acts as, or `null` on a non-collaborative form.                                          |
| expires_at      | Datetime           | When the link expires, or `null` if it does not expire.                                                            |
| single_use      | Boolean            | Same as request body.                                                                                              |
| status          | String             | One of `active`, `redeemed`, `expired`, or `revoked`.                                                              |
| redeemed_at     | Datetime           | When a single-use link was bound to a device, or `null`.                                                           |
| revoked_at      | Datetime           | When the link was revoked, or `null`.                                                                              |

### Errors

| Status | Meaning                                                                                                                                                                                                          |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 400    | The request was invalid. Both `expires_in` and `expires_at` were provided (other than both `null`), the expiry is in the past or more than 10 years out, `fields` was not a mapping, `collaborator_email` was sent for a non-collaborative form or left out of a collaboration-only form, `collaborator_email` was sent with a `user_id` that already has a submission, or your plan does not include this API. |
| 404    | No form matched the `form` identifier.                                                                                                                                                                            |

## List One-Time Links

```python
import requests

url = "https://api.feathery.io/api/form/one-time-link/";
headers = {"Authorization": "Token <API KEY>"}
data = {"form": "My Form", "user_id": "alice_smith_submission"}
result = requests.get(url, params=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/one-time-link/?form=My%20Form&user_id=alice_smith_submission" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/form/one-time-link/?form=My%20Form&user_id=alice_smith_submission";
const headers = { Authorization: "Token <API KEY>" };
fetch(url, { headers })
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "total_pages": 1,
  "current_page": 1,
  "results": [
    {
      "id": "0f8c1e2a-1b3d-4a5e-9c77-2f6b0d4e8a11",
      "user_id": "alice_smith_submission",
      "collaborator_id": null,
      "expires_at": "2026-09-29T17:04:22.118000Z",
      "single_use": true,
      "status": "redeemed",
      "redeemed_at": "2026-09-22T09:12:40.552000Z",
      "revoked_at": null
    }
  ]
}
```

List the one-time links in your current mode (Live/Test), newest first, optionally filtered to one form or one submission. Use it to check whether a link you sent has been opened, has expired, or has been revoked.

<aside class="notice">
Listed links never include <code>token</code> or <code>url</code>. Only the response that creates a link hands out its credential.
</aside>

### HTTP Request

`GET https://api.feathery.io/api/form/one-time-link/`

### Query Parameters

| Parameter | Type            | Description                                                          |
|-----------|-----------------|-------------------------------------------------------------------------|
| form      | Optional String | Only return links for this form, specified by ID, slug, or name.      |
| user_id   | Optional String | Only return links for this submission.                                |

### Response Body

| Parameter    | Type     | Description                                                                                                             |
|--------------|----------|----------------------------------------------------------------------------------------------------------------------------|
| count        | Integer  | The total number of links matching the filters.                                                                          |
| next         | URL      | The URL of the next page of results, or `null`.                                                                          |
| previous     | URL      | The URL of the previous page of results, or `null`.                                                                      |
| total_pages  | Integer  | The total number of pages of results.                                                                                    |
| current_page | Integer  | The page these results come from.                                                                                        |
| results      | Object[] | The links, each with `id`, `user_id`, `collaborator_id`, `expires_at`, `single_use`, `status`, `redeemed_at`, and `revoked_at`, as described above. |

### Errors

| Status | Meaning                                                                        |
|--------|-----------------------------------------------------------------------------------|
| 404    | No form matched the `form` filter.                                              |

## Revoke a One-Time Link

```python
import requests

url = "https://api.feathery.io/api/form/one-time-link/<LINK ID>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.delete(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/one-time-link/<LINK ID>/" \
    -X DELETE \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/form/one-time-link/<LINK ID>/";
const headers = { Authorization: "Token <API KEY>" };
const options = { headers, method: 'DELETE' };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "id": "0f8c1e2a-1b3d-4a5e-9c77-2f6b0d4e8a11",
  "user_id": "alice_smith_submission",
  "collaborator_id": null,
  "expires_at": "2026-09-29T17:04:22.118000Z",
  "single_use": true,
  "status": "revoked",
  "redeemed_at": "2026-09-22T09:12:40.552000Z",
  "revoked_at": "2026-09-22T11:30:05.900000Z"
}
```

Revoke a specific one-time link. The link stops opening its form immediately, and the response returns the link in its final state rather than an empty body. Revoking a link that is already revoked leaves it unchanged.

Revoking does not reopen the submission through its plain `?_id=` URL. A submission that has been given a one-time link stays closed until you create a new link for it.

### HTTP Request

`DELETE https://api.feathery.io/api/form/one-time-link/<LINK ID>/`

### URL Parameters

| Parameter | Type | Description                      |
|-----------|------|-------------------------------------|
| link_id   | UUID | The ID of the link to revoke.     |

### Response Body

The revoked link, in the same shape as a listed link. `token` and `url` are not included.

### Errors

| Status | Meaning                                                    |
|--------|---------------------------------------------------------------|
| 404    | No link in your mode (Live/Test) has that ID.                           |

## Issue an External Review Link

`POST https://api.feathery.io/api/form/review-link/`

An external system can give a reviewer access to one existing submission, its uploaded documents, and selected extraction results. The access is read-only unless the link lets the reviewer [correct extraction results](#corrections). Reviewers can return to the link until it expires or an administrator or the issuing app revokes it.

In **Settings → Developer → OAuth apps**, grant your app **External review links** write access in the environment containing the submission. Exchange the app's client ID and secret for an access token using the client credentials flow. Send the token in an `Authorization: Bearer` header. This endpoint requires the organization's OAuth app with the `review_links:write` scope.

```shell
curl -X POST 'https://api.feathery.io/api/form/review-link/' \
  -H "Authorization: Bearer ${FEATHERY_ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"form":"Policy intake","user_id":"policy-123","reviewer":"j.smith","expires_in":86400}'
```

| Parameter | Type | Description |
|-----------|------|-------------|
| form | String | Required. Form name or public form slug. |
| user_id | String | Required. User ID of the existing submission on this form in the app's environment. |
| reviewer | String | Required. Email address or username of the reviewer in your system, up to 256 characters. |
| extraction_run_ids | Array of UUIDs | Optional. Omit to show every extraction run that belongs to this form, as described below. The runs are looked up each time the link is opened, so runs added after issuance appear too. A list limits the link to those runs: up to 100 IDs, each a run of this user that belongs to this form. If the app also has read, run or write access to **Extractions**, the list can name any extraction run of this user in your organization, including runs that belong to another form or to none. A run of another user or another organization is always refused. An empty array shows only the submission and its uploads. |
| expires_in | Integer | Optional. Positive number of seconds, up to the organization's configured maximum. The initial organization default is 24 hours and the initial maximum is 48 hours. Admins can change both in **Settings → Developer → External review links**, up to 30 days (2,592,000 seconds). |
| mode | String | Optional. `view`, the default, or `edit`, which also lets the reviewer correct extraction results as described below. Issuing an `edit` link requires the app to also have write access to **Extractions**, and the link accepts corrections only while the app keeps it. |

A successful request returns HTTP 201.

```json
{
  "id": "bb525b09-20b9-4aeb-9f1a-c23c66494d90",
  "url": "https://app.feathery.io/external-review/#<signed-review-token>",
  "mode": "view",
  "expires_at": "2027-01-05T18:00:00.482913Z"
}
```

`mode` is `view` or `edit`, as requested. `expires_at` is when the link stops working, as an ISO 8601 timestamp in UTC with microseconds.

Give the requesting reviewer the complete `url`, including the fragment after `#`. Keep the link ID for revocation. Feathery returns the URL only once and stores a hash of its secret. If you lose the URL, revoke the link and issue a new one.

**Anyone with the URL can use it until it expires or is revoked.** Feathery records the reviewer supplied by your app without verifying who opens the link. Check each requester's access to the record before issuing a link. If the app needs to save the URL for retrieval after a refresh, store it privately for that requester and record. Keep it out of shared fields, exports and logs. Issue a separate link for each reviewer.

A run belongs to this form when it was started from this form and read only this form's own data. Every file it read must come from this form's file upload fields. Every answer named in an AI query's questions or criteria or in the extraction's context rules must come from a field placed on this form. A prompt that names a password, PIN, payment or hidden field keeps the run off the form, even if the field appears on it. Runs a logic rule chains from one of this form's runs count as started from it.

A run from email intake reads the email and its attachments. It belongs to each form the inbox routed the email to that places every field its prompts name.

The same rules apply to new runs started by a form's server-side logic rules. Older server-side runs that did not record the form remain unassigned. Other runs that do not belong to the form include

- runs started from the dashboard or through [Extract Data from Documents](#extract-data-from-documents)
- other runs given files by URL or attachment
- runs reading another form's upload fields or answers
- runs chained from a run that does not belong to this form

Runs from before external review links were available belong to a form only when all of these hold:

- the run is of an email inbox's extraction, for a user that inbox's email intake created
- the run itself recorded when the inbox received the email
- every submission of that user is in the run's organization and was created within five minutes of the user
- when the upgrade ran, the extraction's saved configuration, including any draft, named no answer in its prompts

Such a run belongs to every form the user has a submission on. A dashboard or API rerun does not inherit the inbox's forms. An app with access to **Extractions** can still name this user's runs in `extraction_run_ids` when their origin is unknown.

The link shows each run's state: `complete`, `pending` while it is still running or if it never reported a result, or `failed`. It never shows why a run failed. A run's results, extracted images included, are shown only once it is complete. For a run that is not complete, the link shows only its state and the documents it read.

**Hide from Review** hides a question's extracted values and images from the reviewer. It does not redact the source documents or the submission's own answers.

When Feathery can match a value to a location in a shared document, the reviewer can open the corresponding page, spreadsheet cells or text passage next to that value. A value can still appear without a source, for example when its location is missing or ambiguous.

Rerunning an extraction replaces its earlier run. A link issued with `extraction_run_ids` stops showing a replaced run and does not show the new one, so issue a fresh link to share it. A link issued without `extraction_run_ids` shows the new run when it belongs to this form, as described above. A rerun that does not belong to it, such as one started anywhere else, removes the run from the link.

A link stops working when it expires or is revoked. Deleting an app in **Settings → Developer → OAuth apps** revokes every active link it issued. Rotating or revoking the app's client secret does not affect its links.

Feathery checks the issuing app's current permissions on every request. A link is unavailable while the organization lacks API access or the app lacks `review_links:write`. If the app loses all **Extractions** access, a link with `extraction_run_ids` can show only the selected runs that belong to this form. Restoring permissions can restore access until the link expires. Revoke the link to end access permanently.

### Corrections

On an `edit` link, the reviewer can correct a value of an extraction result when all of these hold:

- The result comes from a completed run the link shows, and the run has finished locating its values in the documents.
- The result is saved to a field placed on this form. Results saved to hidden fields, to another form's fields or to file upload fields, and images, can't be corrected.
- The team's review page can apply the result through a current document extraction question. Removed questions, standalone AI queries and results displayed as comparison snapshots are read-only.
- Each of its values is text, a number up to 9,007,199,254,740,991 in magnitude, or true/false. Lists, objects, and text that parses as a JSON object or array can't be corrected.
- It has a single value, unless its field is repeated. When a team member applies the run's results with **Save** in Feathery, a field that isn't repeated gets only the first value.
- The app that issued the link still has write access to **Extractions**.

A correction must keep the value's type and must be a value the field accepts. Password, PIN and payment fields, and results saved to them, are never shown. A `view` link shows the same results without the option to correct them.

An `edit` link becomes view-only while the app lacks write access to **Extractions**. The reviewer page checks access once a minute while visible. If permissions change what a link can show or edit, the page clears the review and asks the reviewer to reload. Revocation cannot remove copies a reviewer has already downloaded.

A correction changes only the extraction result. It does not change the submission's data, run integrations, webhooks or logic rules, change the submission's completion, or count as feedback on confidence scores. It waits on the run as an edit that has not been applied, and a team member applies it to the submission with **Save** when reviewing the run in Feathery, as for an edit made there.

If a result changes while a team member is reviewing it, Feathery asks them to reload and check the latest value before saving the run.

Correcting a free-form answer clears its confidence score. Other values keep their confidence score. If the run has an overall confidence score, it is recalculated.

Each correction that changes a value is recorded in the link's [history](#link-history), not in the audit log. Saving the value a result already has changes and records nothing, so saving it again is harmless. If the result changed after the reviewer loaded it, the correction is refused and the reviewer sees the current value.

### Link History

Each link keeps a history that an administrator can see in **Results** and the issuing app can read with [List External Review Link Events](#list-external-review-link-events). It records when the link was issued, opened, expired or revoked, each document the reviewer opened, with its file name, and each correction the reviewer saved, with the result it corrected. Opens and corrections record the reviewer's IP address and user agent. Every correction that changes a value is recorded, without the old or new value. Repeated opens of the link, or of the same document, from the same IP address within 5 minutes are recorded once. IPv6 addresses in the same /64 network count as the same address. Entries made by the issuing app keep the app's name from that time, even after the app is deleted. Issuing and revoking links, and an app listing its links or reading their history, are also recorded in the [audit log](#list-audit-log-events).

### Errors

| Status | Meaning |
|--------|---------|
| 400    | Invalid `expires_in`, `mode` or `extraction_run_ids`, for example a lifetime above the organization maximum, a run of another user, or a run that does not belong to this form when the app has no access to **Extractions**. |
| 401    | The access token is missing, invalid or expired. |
| 403    | The token is not from an organization OAuth app with the `review_links:write` scope, the organization's plan does not include API access, or `mode` is `edit` and the app has no write access to **Extractions** (`extractions:write`). |
| 404    | No such form, or no submission from that user on it in the app's mode (Live/Test). |
| 415    | The request body is not JSON. Send `Content-Type: application/json`. |

## Revoke an External Review Link

`DELETE https://api.feathery.io/api/form/review-link/<LINK ID>/`

Use the issuing app's access token with the `review_links:write` scope. Revocation stops subsequent reads of the submission and documents. Success, including revoking a link that already expired or was revoked, returns HTTP 204 with an empty body.

```shell
curl -X DELETE 'https://api.feathery.io/api/form/review-link/<LINK ID>/' \
  -H "Authorization: Bearer ${FEATHERY_ACCESS_TOKEN}"
```

An administrator can also open the form's submission in **Results** and use **External review links** to see link activity and revoke an individual link.

### Errors

| Status | Meaning |
|--------|---------|
| 401    | The access token is missing, invalid or expired. |
| 403    | The token is not from an organization OAuth app with the `review_links:write` scope, or the organization's plan does not include API access. |
| 404    | This app did not issue a link with that ID in its mode (Live/Test). |

## List External Review Links

`GET https://api.feathery.io/api/form/review-link/`

Use the issuing app's access token with the `review_links:write` scope. The response lists the links this app issued in its mode (Live/Test), newest first, optionally filtered to one form or one submission. Links issued by other apps are not included.

For more than 10,000 matches, `count` and `total_pages` reflect the first 10,000. Follow `next` until it is `null` to read the entire list.

```shell
curl 'https://api.feathery.io/api/form/review-link/?form=Policy%20intake&user_id=policy-123' \
  -H "Authorization: Bearer ${FEATHERY_ACCESS_TOKEN}"
```

> The above command outputs JSON structured like this:

```json
{
  "count": 1,
  "has_more": false,
  "next": null,
  "previous": null,
  "total_pages": 1,
  "current_page": 1,
  "results": [
    {
      "id": "bb525b09-20b9-4aeb-9f1a-c23c66494d90",
      "form_id": "kq8V3s",
      "user_id": "policy-123",
      "reviewer": "j.smith",
      "mode": "view",
      "status": "active",
      "created_at": "2027-01-04T18:00:00.482913Z",
      "expires_at": "2027-01-05T18:00:00.482913Z",
      "revoked_at": null
    }
  ]
}
```

<aside class="notice">
Listed links never include <code>url</code>. Only the response that issues a link hands it out.
</aside>

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| form | String (Optional) | Only return links for this form, specified by name or public form slug. |
| user_id | String (Optional) | Only return links for this user's submissions. |
| page | Integer (Optional) | Page number. Defaults to 1. |
| page_size | Integer (Optional) | Results per page. Defaults to 50, max 100. |

### Response Body

| Parameter | Type | Description |
|-----------|------|-------------|
| count | Integer | The number of links matching the filters, capped at 10,000. |
| has_more | Boolean | `true` when more than 10,000 links match. Use `next` to tell whether another page follows this one. |
| next | URL | The URL of the next page of results, or `null`. |
| previous | URL | The URL of the previous page of results, or `null`. |
| total_pages | Integer | Pages covered by `count`. Additional pages are available when `has_more` is `true`. |
| current_page | Integer | The page these results come from. |
| results | Object[] | The links, each with the parameters below. |

| Parameter | Type | Description |
|-----------|------|-------------|
| id | UUID | The link ID returned when the link was issued. |
| form_id | String | The form's live public slug, as used in its live URL, or `null` if the form has none. |
| user_id | String | User ID of the submission the link opens. |
| reviewer | String | The reviewer given when the link was issued. |
| mode | String | `view` or `edit` at issuance. The app's current permissions can limit corrections. |
| status | String | `active`, `expired` or `revoked`. An active link still requires the app's current permissions. A revoked link stays `revoked` after its expiry time. |
| created_at | Datetime | When the link was issued. |
| expires_at | Datetime | When the link stops working, or stopped. |
| revoked_at | Datetime | When the link was revoked, or `null`. |

### Errors

| Status | Meaning |
|--------|---------|
| 401    | The access token is missing, invalid or expired. |
| 403    | The token is not from an organization OAuth app with the `review_links:write` scope, or the organization's plan does not include API access. |
| 404    | No form matched the `form` filter. |

## List External Review Link Events

`GET https://api.feathery.io/api/form/review-link/<LINK ID>/events/`

Use the issuing app's access token with the `review_links:write` scope. The response is the link's [history](#link-history), newest first. It includes the IP address and user agent of each recorded open and correction.

```shell
curl 'https://api.feathery.io/api/form/review-link/<LINK ID>/events/' \
  -H "Authorization: Bearer ${FEATHERY_ACCESS_TOKEN}"
```

> The above command outputs JSON structured like this:

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "total_pages": 1,
  "current_page": 1,
  "results": [
    {
      "action": "document_opened",
      "occurred_at": "2027-01-04T18:12:31.104772Z",
      "reviewer": "j.smith",
      "actor": "j.smith",
      "actor_name": null,
      "detail": "policy.pdf",
      "ip": "203.0.113.7",
      "user_agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"
    },
    {
      "action": "issued",
      "occurred_at": "2027-01-04T18:00:00.482913Z",
      "reviewer": "j.smith",
      "actor": "<CLIENT ID>",
      "actor_name": "Claims portal",
      "detail": "",
      "ip": "",
      "user_agent": ""
    }
  ]
}
```

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| page | Integer (Optional) | Page number. Defaults to 1. |
| page_size | Integer (Optional) | Results per page. Defaults to 50, max 100. |

### Response Body

A paginated object like the one from [List External Review Links](#list-external-review-links), whose `results` are events with these parameters.

| Parameter | Type | Description |
|-----------|------|-------------|
| action | String | `issued`, `opened`, `document_opened`, `edited`, `expired` or `revoked`. |
| occurred_at | Datetime | When it happened. |
| reviewer | String | The reviewer given when the link was issued. |
| actor | String | The app's client ID when an app issued or revoked the link, the administrator's email when an administrator revoked it or deleted the app, or `system` for `expired`. For `opened`, `document_opened` and `edited`, this repeats the app-supplied `reviewer`. It does not verify who used the URL. |
| actor_name | String | The app's name at the time, for events the app wrote, otherwise `null`. |
| detail | String | The file name for `document_opened`. For `edited`, the extraction's name and the result's label, as `W-2: Employer`, followed by ` (value 2)` with the value's position when the result has several values. Otherwise empty. |
| ip | String | The requester's IP address for `opened`, `document_opened` and `edited`, otherwise empty. |
| user_agent | String | The requester's user agent for `opened`, `document_opened` and `edited`, otherwise empty. |

### Errors

| Status | Meaning |
|--------|---------|
| 401    | The access token is missing, invalid or expired. |
| 403    | The token is not from an organization OAuth app with the `review_links:write` scope, or the organization's plan does not include API access. |
| 404    | This app did not issue a link with that ID in its mode (Live/Test). |

## Retrieve Form Defaults

```python
import requests

url = "https://api.feathery.io/api/form/default/";

headers = {"Authorization": "Token <API KEY>"}

result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/default/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/form/default/";
const headers = {Authorization: "Token <API KEY>"};
fetch(url, {headers})
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "defaults": {
    "clear_hide_if_fields": true,
    "track_users": false
  }
}
```

Fetch the form settings your team applies to newly created forms.

### HTTP Request

`GET https://api.feathery.io/api/form/default/`

### Response Body

| Parameter | Type   | Description                                                                                                                             |
|-----------|--------|-------------------------------------------------------------------------------------------------------------------------------------|
| defaults  | Object | The settings a newly created form is given. Your workspace's own defaults, merged over any inherited from a parent workspace |

## Set Form Defaults

```python
import requests

url = "https://api.feathery.io/api/form/default/";

data = {
    "clear_hide_if_fields": True,
    "error_type": "inline",
    "track_users": False,
}

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.patch(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/form/default/" \
    -X PATCH \
    -d "{'clear_hide_if_fields': true, 'error_type': 'inline', 'track_users': false}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/form/default/";
const data = {
    clear_hide_if_fields: true,
    error_type: 'inline',
    track_users: false
};
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'PATCH',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "defaults": {
    "clear_hide_if_fields": true,
    "error_type": "inline",
    "track_users": false
  }
}
```

Set the form settings your team applies to newly created forms, so you don't have to
configure them one form at a time.

These defaults only apply to forms created **after** they are set. Existing forms are
never modified, and a form's settings are never re-synced after it is created. They are
applied to forms created from scratch and to forms created from a template (including
`POST /api/form/` and workspace template population), but not to a straight duplicate of an
existing form, which always keeps its source form's settings.

If your workspace is under a parent, it inherits the parent's defaults.
Any setting the workspace defines itself takes precedence for that setting.

The request sets the settings you send and leaves the rest of your defaults as they were,
so you only have to send what you're changing. The `defaults` you get back can therefore
include settings you didn't send, both ones you set earlier and ones inherited from a
parent workspace.

### HTTP Request

`PATCH https://api.feathery.io/api/form/default/`

### Request Body Parameters

Every parameter is optional. Any setting not listed here cannot be defaulted.

| Parameter                           | Type    | Default          | Description                                                                          |
|-------------------------------------|---------|------------------|--------------------------------------------------------------------------------------|
| redirect_url                        | String  | null             | URL to send the user to after they complete the form                                 |
| error_type                          | String  | `html5`          | How validation errors display. `html5` or `inline`                                   |
| autocomplete                        | Boolean | true             | Allow the browser to autocomplete fields                                             |
| autofocus                           | Boolean | true             | Focus the first field automatically                                                  |
| enter_submit                        | Boolean | true             | Submit the step when the user presses Enter                                          |
| autoscroll                          | String  | `top_of_form`    | Scroll behavior between steps. `none`, `top_of_form`, or `top_of_window`             |
| brand_position                      | String  | `bottom_right`   | Feathery branding position. `top_left`, `top_right`, `bottom_left`, or `bottom_right` |
| complete_required_fields_submission | Boolean | true             | Mark a submission complete once all required fields are filled                       |
| completion_behavior                 | String  | `""`             | What happens after completion. `""` (hide), `redirect`, or `show_completed_screen`   |
| track_users                         | Boolean | true             | Track users via cookie or fingerprint                                                |
| save_user_data                      | Boolean | true             | Save submitted user data                                                             |
| save_user_location                  | Boolean | false            | Save the user's location                                                             |
| is_authenticated                    | String  | `none`           | Authentication required to open the form. `none`, `email_login`, or `sso`            |
| hide_logout_button                  | Boolean | false            | Hide the log out button on authenticated forms                                       |
| allow_edits                         | Boolean | true             | Let users edit a submission after completing it                                      |
| save_hide_if_fields                 | Boolean | false            | Save conditionally hidden field values on submit                                     |
| clear_hide_if_fields                | Boolean | false            | Clear conditionally hidden field values when they become hidden                      |
| save_url_params                     | Boolean | false            | Save URL query parameters onto the submission                                        |
| track_hashes                        | Boolean | true             | Track step navigation in the URL hash                                                |

### Response Body

Same as `GET https://api.feathery.io/api/form/default/`.

# Fields

## Create Hidden Fields

```python
import requests

url = "https://api.feathery.io/api/field/hidden/";

data = {"id": "NewField", "type": "json_value", "server_side": False, "tags": {"category": "employment", "group": "work_history"}}

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.post(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/field/hidden/" \
    -X POST \
    -d "{'id': 'NewField', 'type': 'json_value', 'server_side': false, 'tags': {'category': 'employment', 'group': 'work_history'}}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/field/hidden/";
const data = {"id": "NewField", "type": "json_value", "server_side": false, "tags": {"category": "employment", "group": "work_history"}}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "id": "NewField",
  "internal_id": "42cbfa02-7c80-4db9-aedf-0ae7e7c00d5a",
  "type": "json_value",
  "server_side": false,
  "tags": {"category": "employment", "group": "work_history"},
  "created_at": "2025-09-17T18:47:58.117032Z",
  "updated_at": "2025-09-17T18:47:58.117036Z"
}
```

Create multiple hidden fields in your Feathery account by passing an array of field objects. Bulk creation is limited to 100 fields per request.

### HTTP Request

`POST https://api.feathery.io/api/field/hidden/`

### Request Body Parameters

| Parameter   | Type        | Description                                                                                                       |
|-------------|-------------|-------------------------------------------------------------------------------------------------------------------|
| id          | String      | A new unique ID for the hidden field to create                                                                    |
| type        | String Enum | The type of value in the hidden field: `json_value` (any format), `number_value` (numerical), `text_value` (text) |
| server_side | Boolean     | Whether the field is server-side only                                                                             |
| tags        | Object (Optional) | An object mapping string keys to string values. Max 10KB. |

### Response Body

| Parameter   | Type        | Description                                      |
|-------------|-------------|--------------------------------------------------|
| id          | String      | The unique ID of the hidden field                |
| internal_id | String      | Feathery-internal identifier of the hidden field |
| type        | String Enum | The type of value in the hidden field: `json_value` (any format), `number_value` (numerical), `text_value` (text) |
| server_side | Boolean     | Whether the field is server-side only            |
| tags        | Object      | An object mapping string keys to string values |
| created_at  | Datetime    | When this field was created                      |
| updated_at  | Datetime    | When this field was last updated                 |

### Deprecated

`POST https://api.feathery.io/api/form/hidden_field/` — Use `/api/field/hidden/` instead. This endpoint accepts and returns an array of objects and does not include `internal_id`, `created_at`, or `updated_at` in the response.

## Edit Hidden Fields

```python
import requests

url = "https://api.feathery.io/api/field/hidden/detail/";

data = [{"id": "NewField", "type": "text_value", "server_side": True, "tags": {"category": "employment", "group": "work_history"}}]

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.patch(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/field/hidden/detail/" \
    -X PATCH \
    -d "[{'id': 'NewField', 'type': 'text_value', 'server_side': true, 'tags': {'category': 'employment', 'group': 'work_history'}}]" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/field/hidden/detail/";
const data = [{"id": "NewField", "type": "text_value", "server_side": true, "tags": {"category": "employment", "group": "work_history"}}]
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'PATCH',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "id": "NewField",
    "internal_id": "42cbfa02-7c80-4db9-aedf-0ae7e7c00d5a",
    "type": "text_value",
    "server_side": true,
    "tags": {"category": "employment", "group": "work_history"},
    "created_at": "2025-09-17T18:47:58.117032Z",
    "updated_at": "2025-09-17T18:47:58.117036Z"
  }
]
```

Edit one or more hidden fields in your Feathery account by passing an array of field objects. Bulk edits are limited to 100 fields per request.

### HTTP Request

`PATCH https://api.feathery.io/api/field/hidden/detail/`

### Request Body Parameters

An array of objects with the following properties:

| Parameter   | Type                   | Description                                                                                                       |
|-------------|------------------------|-------------------------------------------------------------------------------------------------------------------|
| id          | String                 | The unique ID of the hidden field to edit                                                                         |
| type        | String Enum (Optional) | The type of value in the hidden field: `json_value` (any format), `number_value` (numerical), `text_value` (text) |
| server_side | Boolean (Optional)     | Whether the field is server-side only                                                                             |
| tags        | Object (Optional)      | An object mapping string keys to string values. Replaces the field's existing tags. Max 10KB. |

### Response Body

An array of objects with the following properties:

| Parameter   | Type        | Description                                      |
|-------------|-------------|--------------------------------------------------|
| id          | String      | The unique ID of the hidden field                |
| internal_id | String      | Feathery-internal identifier of the hidden field |
| type        | String Enum | The type of value in the hidden field: `json_value` (any format), `number_value` (numerical), `text_value` (text) |
| server_side | Boolean     | Whether the field is server-side only            |
| tags        | Object      | An object mapping string keys to string values |
| created_at  | Datetime    | When this field was created                      |
| updated_at  | Datetime    | When this field was last updated                 |

## List Hidden Fields

```python
import requests

url = "https://api.feathery.io/api/field/hidden/";
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/field/hidden/" \
    -X GET \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/field/hidden/";
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'GET'
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "id": "employmentType",
    "internal_id": "42cbfa02-7c80-4db9-aedf-0ae7e7c00d5a",
    "type": "json_value",
    "server_side": false,
    "tags": {"category": "employment", "group": "work_history"},
    "created_at": "2025-09-17T18:47:58.117032Z",
    "updated_at": "2025-09-17T18:47:58.117036Z"
  }
]
```

List all hidden fields in your Feathery account.

### HTTP Request

`GET https://api.feathery.io/api/field/hidden/`

### Response Body

An array of objects with the following properties:

| Parameter   | Type        | Description                                      |
|-------------|-------------|--------------------------------------------------|
| id          | String      | The unique ID of the hidden field                |
| internal_id | String      | Feathery-internal identifier of the hidden field |
| type        | String Enum | The type of value in the hidden field: `json_value` (any format), `number_value` (numerical), `text_value` (text) |
| server_side | Boolean     | Whether the field is server-side only            |
| tags        | Object      | An object mapping string keys to string values |
| created_at  | Datetime    | When this field was created                      |
| updated_at  | Datetime    | When this field was last updated                 |

### Deprecated

`GET https://api.feathery.io/api/form/hidden_field/` — Use `/api/field/hidden/` instead.

## Delete Hidden Fields

```python
import requests

url = "https://api.feathery.io/api/field/hidden/delete/";

data = {"field_ids": ["field1", "field2"]}

headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}

result = requests.delete(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/field/hidden/delete/" \
    -X DELETE \
    -d "{'field_ids': ['field1', 'field2']}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/field/hidden/delete/";
const data = {"field_ids": ["field1", "field2"]}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers,
    method: 'DELETE',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "field_ids": ["field1", "field2"]
}
```

Delete one or more hidden fields from your Feathery account.

### HTTP Request

`DELETE https://api.feathery.io/api/field/hidden/delete/`

### Request Body Parameters

| Parameter | Type            | Description                                 |
|-----------|-----------------|---------------------------------------------|
| field_ids | Array of String | The unique IDs of the hidden fields to delete |

### Response Body

| Parameter | Type            | Description                              |
|-----------|-----------------|------------------------------------------|
| field_ids | Array of String | The unique IDs of the hidden fields that were deleted |

# Logs

## List API Connector Errors

```python
import requests

url = "https://api.feathery.io/api/logs/api-connector/<Form ID>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/logs/api-connector/<Form ID>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/logs/api-connector/<Form ID>/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "url": "https://api.com",
    "status_code": 401,
    "request": "{'data': {'param1': ...",
    "response": "{'response': 'My m....",
    "created_at": "2020-06-03T00:00:00+00:00"
  }
]
```

List all recent response errors from API connector requests triggered from Feathery forms, up to the last week of data.

### HTTP Request

`GET https://api.feathery.io/api/logs/api-connector/<Form ID>/`

### Request Query Parameters

| Parameter  | Type                | Description                          |
|------------|---------------------|--------------------------------------|
| start_time | Datetime (Optional) | Only return errors after this time.  |
| end_time   | Datetime (Optional) | Only return errors before this time. |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter   | Type        | Description                                                   |
|-------------|-------------|---------------------------------------------------------------|
| url         | String      | The endpoint URL that returned an error                       |
| status_code | Number      | The erroring status code returned                             |
| request     | JSON string | The API request parameters, truncated if above 400 characters |
| response    | JSON string | The API response, truncated if above 400 characters           |
| created_at  | Datetime    | When this error was received.                                 |

## List Webhook Errors

```python
import requests

url = "https://api.feathery.io/api/logs/webhook/<Form ID>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/logs/webhook/<Form ID>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/logs/webhook/<Form ID>/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "url": "https://example.com/webhook",
    "status_code": 503,
    "request": "{\"field\": \"value\"}",
    "response": "Service Unavailable",
    "created_at": "2020-06-03T00:00:00+00:00"
  }
]
```

List all recent webhook delivery errors triggered from Feathery forms, including HTTP 4xx/5xx responses and connection/timeout failures, up to the last week of data.

### HTTP Request

`GET https://api.feathery.io/api/logs/webhook/<Form ID>/`

### Request Query Parameters

| Parameter  | Type                | Description                          |
|------------|---------------------|--------------------------------------|
| start_time | Datetime (Optional) | Only return errors after this time.  |
| end_time   | Datetime (Optional) | Only return errors before this time. |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter   | Type        | Description                                                                                          |
|-------------|-------------|------------------------------------------------------------------------------------------------------|
| url         | String      | The webhook URL that returned an error                                                               |
| status_code | Number      | The HTTP status code returned. `0` indicates a connection or timeout failure with no HTTP response.  |
| request     | JSON string | The webhook request body, truncated if above 1200 characters                                         |
| response    | JSON string | The webhook response, truncated if above 1200 characters                                             |
| created_at  | Datetime    | When this error was received.                                                                        |

## List Emails Sent From Form

```python
import requests

url = "https://api.feathery.io/api/logs/email/form/<Form ID>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/logs/email/form/<Form ID>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/logs/email/form/<Form ID>/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "template_id": "9fa8a3c1-7b71-40b1-8497-241e222d7c39",
    "recipients": [
      "mary@feathery.io",
      "richard@feathery.io"
    ],
    "subject": "",
    "created_at": "2020-10-20T00:00:00.0+00:00"
  }
]
```

List all recent emails sent via Feathery's [email integration](https://feathery.io/integrations/email), up to the last week of data.

### HTTP Request

`GET https://api.feathery.io/api/logs/email/form/<Form ID>/`

### Request Query Parameters

| Parameter  | Type                | Description                               |
|------------|---------------------|-------------------------------------------|
| start_time | Datetime (Optional) | Only return emails sent after this time.  |
| end_time   | Datetime (Optional) | Only return emails sent before this time. |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter   | Type     | Description                                                                  |
|-------------|----------|------------------------------------------------------------------------------|
| template_id | UUID     | The ID of the email template in the integration this email was based off of. |
| recipients  | Array    | The recipient addresses this email was sent to.                              |
| subject     | String   | The subject of this email.                                                   |
| created_at  | Datetime | When this email was sent.                                                    |

## List Forwarded AI Extraction Emails

```python
import requests

url = "https://api.feathery.io/api/logs/email/extraction/<Extraction ID>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/logs/email/extraction/<Extraction ID>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/logs/email/extraction/<Extraction ID>/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "sender": "Alice <alice_smith_submission>",
    "subject": "",
    "group_name": "Group A",
    "prefix": "",
    "recipients": [
      "mary@feathery.io",
      "richard@feathery.io"
    ],
    "created_at": "2020-10-20T00:00:00.0+00:00",
    "user_id": "user_1"
  }
]
```

List emails that triggered an AI extraction and were then forwarded.

### HTTP Request

`GET https://api.feathery.io/api/logs/email/extraction/<Extraction ID>/`

### Request Query Parameters

| Parameter  | Type                | Description                                               |
|------------|---------------------|-----------------------------------------------------------|
| start_time | Datetime (Optional) | Only return emails forwarded after this time.             |
| end_time   | Datetime (Optional) | Only return emails forwarded before this time.            |
| user_id    | String (Optional)   | The user (if identified) who triggered the AI extraction. |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter  | Type     | Description                                                                 |
|------------|----------|-----------------------------------------------------------------------------|
| sender     | String   | The name and address of the original email sender.                          |
| recipients | Array    | The recipient addresses this email was forwarded to.                        |
| group_name | String   | The name of the email group which the forward recipients are defined under. |
| prefix | String   | The prefix added before the forwarded email subject. |
| subject    | String   | The subject of this email.                                                  |
| user_id    | String   | The user (if identified) who triggered the AI extraction.                   |
| created_at | Datetime | When this email was forwarded.                                              |

## List Email Issues

```python
import requests

url = "https://api.feathery.io/api/logs/email/issues/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/logs/email/issues/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/logs/email/issues/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "event_type": "Bounce",
    "recipients": [
      "mary@feathery.io",
      "richard@feathery.io",
      "non@example.com"
    ],
    "rejected_recipients": [
      "non@example.com"
    ],
    "subject": "",
    "sender": "alice@feathery.io",
    "created_at": "2020-06-02T00:00:00Z"
  }
]
```

List all Bounce and Complaint events that occured when sending emails using Feathery.

### HTTP Request

`GET https://api.feathery.io/api/logs/email/issues/`

### Request Query Parameters

| Parameter  | Type                | Description                                       |
|------------|---------------------|---------------------------------------------------|
| event_type | String (Optional)   | Either 'Bounce' or 'Complaint'. Defaults to both. |
| start_time | Datetime (Optional) | Only return emails sent after this time.          |
| end_time   | Datetime (Optional) | Only return emails sent before this time.         |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter           | Type     | Description                                     |
|---------------------|----------|-------------------------------------------------|
| event_type          | String   | Either 'Bounce' or 'Complaint'.                 |
| recipients          | Array    | The recipient addresses this email was sent to. |
| rejected_recipients | Array    | The recipient addresses that were rejected.     |
| subject             | Datetime | The subject of this email.                      |
| created_at          | Datetime | When this event occured.                        |

## List Quik Integration Requests

```python
import requests

url = "https://api.feathery.io/api/logs/quik/<Form ID>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/logs/quik/<Form ID>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/logs/quik/<Form ID>/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "url": "https://websvcs.quikforms.com/rest/quikformsengine/qfe/execute/html",
    "status_code": 200,
    "request": {"FormFields":  []},
    "response": {"data": []},
    "created_at": "2020-06-03T00:00:00+00:00"
  }
]
```

List all recent Quik integration requests and responses triggered from Feathery forms, up to the last week of data.

### HTTP Request

`GET https://api.feathery.io/api/logs/quik/<Form ID>/`

### Request Query Parameters

| Parameter  | Type                | Description                           |
|------------|---------------------|---------------------------------------|
| start_time | Datetime (Optional) | Only return requests after this time. |
| end_time   | Datetime (Optional) | Only return errors before this time.  |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter   | Type        | Description                             |
|-------------|-------------|-----------------------------------------|
| url         | String      | The Quik API URL that returned an error |
| status_code | Number      | The status code returned                |
| request     | JSON string | The API request parameters              |
| response    | JSON string | The API response                        |
| created_at  | Datetime    | When this request was made.             |

## List Audit Log Events

```python
import time
import requests

url = "https://api.feathery.io/api/logs/audit/"
headers = {"Authorization": "Token <API KEY>"}
params = {"start": "2026-09-01T00:00:00Z", "category": "config_change"}

events = []
while True:
    result = requests.get(url, headers=headers, params=params)
    result.raise_for_status()
    body = result.json()
    events.extend(body["events"])
    if not body["next_cursor"]:
        break
    if result.status_code == 202:
        time.sleep(int(result.headers.get("Retry-After", 2)))
    # Later calls send only the cursor, never the original filters.
    params = {"cursor": body["next_cursor"]}
print(events)
```

```shell
curl "https://api.feathery.io/api/logs/audit/?start=2026-09-01T00:00:00Z&category=config_change" \
    -H "Authorization: Token <API KEY>"

# Next page, or collect a query that returned 202
curl "https://api.feathery.io/api/logs/audit/?cursor=<next_cursor>" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const base = "https://api.feathery.io/api/logs/audit/";
const options = { headers: { Authorization: "Token <API KEY>" } };

async function listAuditEvents() {
  const events = [];
  let query = new URLSearchParams({ start: "2026-09-01T00:00:00Z" });
  while (true) {
    const response = await fetch(`${base}?${query}`, options);
    if (!response.ok) throw new Error(`Audit log request failed: ${response.status}`);
    const body = await response.json();
    events.push(...body.events);
    if (!body.next_cursor) return events;
    if (response.status === 202) {
      const wait = Number(response.headers.get("Retry-After") || 2);
      await new Promise((resolve) => setTimeout(resolve, wait * 1000));
    }
    // Later calls send only the cursor, never the original filters.
    query = new URLSearchParams({ cursor: body.next_cursor });
  }
}
listAuditEvents().then((events) => console.log(events));
```

> A completed page (HTTP 200) looks like this:

```json
{
  "status": "complete",
  "next_cursor": "eyJvIjoiNmQ1Y2Y...",
  "events": [
    {
      "event_id": "3f0c2a8e-5b1d-4c7a-9d2e-8a41b6f0c9d3",
      "timestamp": "2026-09-22T17:04:11.482Z",
      "category": "config_change",
      "action": "update",
      "actor_type": "account",
      "actor_id": "b9e1c7d2-40a6-4f3e-8c55-1d2a9e7f6b10",
      "actor_label": "mary@feathery.io",
      "resource_type": "form",
      "resource_id": "c2a7e4f1-9b3d-4e60-a8f2-5d1c7b9e0a34",
      "resource_label": "Onboarding",
      "form_id": "c2a7e4f1-9b3d-4e60-a8f2-5d1c7b9e0a34",
      "form_key": "Onboarding",
      "ip": "203.0.113.24",
      "user_agent": "Mozilla/5.0 ..."
    }
  ]
}
```

> A query that is still running (HTTP 202, with a `Retry-After` header) looks like this:

```json
{
  "status": "pending",
  "next_cursor": "eyJvIjoiNmQ1Y2Y...",
  "events": []
}
```

List your account's audit log: sign-ins, access to submission data, bulk exports, configuration changes and refused requests, newest first.

<aside class="notice">
This endpoint is available only to accounts with the audit log feature enabled or with HIPAA compliance enabled. Other accounts get a 403.
</aside>

Audit log queries can take anywhere from a few seconds to 2-3 minutes to run, depending on the time range and how many events your account has. Short queries return their first page right away. Longer ones return HTTP `202` with `status` set to `pending`, an empty `events` array and a `next_cursor`. Wait for the number of seconds in the `Retry-After` header, then call again with **only** that `cursor`, repeating while the response is still `202`. When the query finishes you get HTTP `200` with the first page. If there are more pages, `next_cursor` is set, and you fetch them the same way. `next_cursor` is `null` on the last page.

<aside class="warning">
Once you have a cursor, send only <code>cursor</code> (and optionally <code>limit</code>). A request that combines <code>cursor</code> with <code>start</code>, <code>end</code>, <code>actor_id</code>, <code>action</code>, <code>category</code> or <code>resource_id</code> is rejected with a 400, because a cursor's filters are fixed when the query starts. Resending the original filters without the cursor starts a new query from the beginning instead of continuing the pending one.
</aside>

<aside class="notice">
Reading the audit log is itself recorded, as a <code>bulk_export</code> event with the action <code>audit_log</code>. Only the first call of each query is recorded. Paging and polling with a cursor are not.
</aside>

### HTTP Request

`GET https://api.feathery.io/api/logs/audit/`

### Request Query Parameters

| Parameter   | Type                | Description                                                                                                                              |
|-------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| start       | Datetime (Optional) | Only return events at or after this time. Defaults to 7 days before `end`.                                                               |
| end         | Datetime (Optional) | Only return events at or before this time. Defaults to now. The range between `start` and `end` may span at most 90 days.               |
| category    | String (Optional)   | One of `login`, `data`, `bulk_export`, `config_change` or `permission_denied`.                                                           |
| action      | String (Optional)   | Only return events with this action, e.g. `view`, `create`, `update`, `delete`, `login`, `publish`, `export`.                            |
| actor_id    | String (Optional)   | Only return events performed by this actor: a dashboard user's ID, or the ID of the mode (Live/Test) whose API key was used.                          |
| resource_id | String (Optional)   | Only return events about this resource, e.g. a form or submission internal ID.                                                                    |
| limit       | Number (Optional)   | Events per page. Defaults to 100, maximum 500. May be sent alongside `cursor` to change the page size.                                   |
| cursor      | String (Optional)   | The `next_cursor` from a previous response. Resumes a pending query or fetches the next page. Cannot be combined with the filters above. |

### Response Body

| Parameter   | Type   | Description                                                                                                      |
|-------------|--------|------------------------------------------------------------------------------------------------------------------|
| status      | String | `complete` (HTTP 200) when `events` holds a page, or `pending` (HTTP 202) while the query is still running.      |
| events      | Array  | The page of events, newest first, described below. Always empty while `status` is `pending`.                     |
| next_cursor | String | Send this as `cursor` to fetch the next page or to collect a pending query. `null` once there are no more pages. |

Each event has the following parameters. Fields that don't apply to an event are omitted.

| Parameter      | Type     | Description                                                                                                            |
|----------------|----------|------------------------------------------------------------------------------------------------------------------------|
| event_id       | String   | Unique ID of the event.                                                                                                |
| timestamp      | Datetime | When the event occurred, in UTC with millisecond precision.                                                            |
| category       | String   | One of `login`, `data`, `bulk_export`, `config_change` or `permission_denied`.                                         |
| action         | String   | What was done, e.g. `view`, `create`, `update`, `delete`, `publish` or `export`.                                       |
| actor_type     | String   | `account` for a dashboard user, `api_key` for a request made with an API key, or `api_client` for an OAuth app acting on its own, such as one issuing an external review link. |
| actor_id       | String   | The dashboard user's ID, the ID of the mode (Live/Test) whose API key was used, or the OAuth app's client ID.                                                 |
| actor_label    | String   | The dashboard user's email, the mode's internal name (`Production` for Live mode, `Development` for Test mode), or the OAuth app's name.                                                                     |
| resource_type  | String   | The kind of resource acted on, e.g. `form`, `submission`, `account` or `organization`.                                 |
| resource_id    | String   | The ID of the resource acted on.                                                                                       |
| resource_label | String   | A human-readable name for the resource, such as a form name or email.                                                  |
| form_id        | String   | The internal ID of the form the resource belongs to, if any.                                                                    |
| form_key       | String   | The name of that form.                                                                                                 |
| mode_id        | String   | The mode (Live/Test) whose API key made the request, for `api_key` actors.                                                         |
| environment_id | String   | Deprecated alias of `mode_id`, still returned for backward compatibility.                                              |
| ip             | String   | The requester's IP address.                                                                                            |
| user_agent     | String   | The requester's user agent.                                                                                            |
| metadata       | Object   | Extra detail specific to the action, such as the fields a configuration change touched or the IDs included in a bulk export. See [Event Metadata](#event-metadata). |

Repeated views of the same resource by the same actor within 5 minutes are recorded as a single `view` event. A list that records the IDs it returned, such as a page of submissions listed through the API, is only collapsed when it returned the same records, so each page you fetch is recorded.

### Event Types

The tables below list every `action` recorded in each category and the `resource_type` values it can carry. New actions and resource types may be added over time, so treat values you don't recognize as valid rather than as errors.

#### login

| Action | Resource types | Recorded when                                                                                    |
|--------|----------------|--------------------------------------------------------------------------------------------------|
| login  | (none)         | A dashboard user signs in.                                                                       |
| switch | organization   | A dashboard user switches to another organization. The event is recorded in the organization they switch into. |

#### data

| Action     | Resource types                                                        | Recorded when                                                                                                                            |
|------------|-----------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| view       | submission, form, task, envelope, extraction, extraction_run, review_link | Submission data is viewed, searched or listed, a document is generated through the API, a form's integration logs, tasks, envelopes, extractions or extraction results are read, or an OAuth app lists its external review links or reads a link's history. |
| create     | submission, review_link                                               | A submission is created through the API, or an OAuth app issues an external review link.                                                 |
| update     | submission, extraction_run                                            | Submission values or status are edited, an API submission updates an existing user, or extraction results are edited.                   |
| delete     | submission, envelope, extraction_run, review_link                     | A submission, document envelope or extraction run is deleted, individually or in bulk, or an external review link is revoked by its app or an administrator. Links revoked because their OAuth app was deleted appear in each link's history, not as separate events here. |
| import     | submission                                                            | Submissions are bulk uploaded.                                                                                                           |
| claim      | submission                                                            | A user claims a submission's task.                                                                                                       |
| reassign   | task                                                                  | Tasks are reassigned in bulk.                                                                                                            |
| set_status | task                                                                  | A task's status is set.                                                                                                                  |
| run        | extraction                                                            | An AI extraction is run.                                                                                                                 |
| commit     | extraction_run                                                        | An extraction run's results are committed to a submission.                                                                              |

#### bulk_export

| Action    | Resource types                  | Recorded when                                                                                     |
|-----------|---------------------------------|---------------------------------------------------------------------------------------------------|
| csv       | form, extraction, organization  | A form's submissions, an extraction's results or the team member list is exported as CSV.         |
| pdf       | form                            | Submission PDFs are generated through the API. `metadata` lists the submissions included.          |
| export    | form                            | A batch of a form's submissions is exported through the API. `metadata` holds the submission count. |
| bundle    | submission                      | A submission's export bundle is generated.                                                        |
| audit_log | (none)                          | The audit log is queried.                                                                         |

#### config_change

| Action   | Resource types                                                                                                                         | Recorded when                                                                                                     |
|----------|----------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| create   | form, field, hidden_field, custom_field, environment, integration, api_connector, ai_api_connector, extraction, organization, user_group | One of these is created. `environment` refers to a mode (Live/Test) and only appears on older events. `organization` is a new workspace; `integration` includes connecting an OAuth account.   |
| update   | form, field, hidden_field, custom_field, environment, integration, api_connector, ai_api_connector, extraction, organization, account, user_group, logic_rule, shared_code | One of these is changed. `environment` refers to a mode (Live/Test) and only appears on older events. `account` covers a team member's profile, role, permissions and group memberships, and API key rotation. `user_group` covers renaming a group, changing what it grants access to, and adding members. Edits to a form's logic rules and shared code are recorded as `update` on `form`; `logic_rule` and `shared_code` mean a saved version of one was created. |
| delete   | form, field, hidden_field, custom_field, environment, integration, api_connector, ai_api_connector, extraction, organization, account, user_group | One of these is deleted. `environment` refers to a mode (Live/Test) and only appears on older events. `form` and `extraction` also cover discarding an unpublished draft; `integration` means an OAuth account was disconnected; `account` means a user deleted their own account.                                  |
| invite   | organization                                                                                                                           | Users are invited to the organization or a workspace. For invites sent from the dashboard's team page, `metadata` lists the invited emails.                        |
| uninvite | account                                                                                                                                | A user is removed from the organization.                                                                          |
| publish  | extraction                                                                                                                             | An extraction draft is published.                                                                                 |
| promote  | form                                                                                                                                   | A form's staging copy is promoted to live.                                                                            |
| import   | form                                                                                                                                   | Feathery staff import a form migration package into your account.                                                |
| export   | form                                                                                                                                   | Feathery staff package your forms for migration.                                                                  |

Changing the organization's external review link lifetimes is recorded as an `update` on `organization`.

`config_change` `update` events name the fields that changed in `metadata.changes`, except on `integration`, whose updates don't list fields. Values are recorded only for roles, permissions and group access, as described in [Event Metadata](#event-metadata).

Removing a member from a group is recorded as an `update` on the member's `account`, whose `user_groups` change shows the group they left.

#### permission_denied

A `permission_denied` event is recorded when a signed-in dashboard user or a valid API key makes a request that is refused as forbidden (HTTP `403`). When the refused endpoint records events, the event carries the `action` and `resource_type` that endpoint records. Otherwise it carries a bare `view`, `create`, `update` or `delete` matching the HTTP method. `metadata` holds the refused `method` and `path`.

Requests that fail authentication, such as an invalid or expired API key or a failed sign-in, can't be attributed to your account and aren't recorded.

### Event Metadata

> A role change and a group rename look like this:

```json
{
  "category": "config_change",
  "action": "update",
  "resource_type": "account",
  "resource_label": "sam@example.com",
  "metadata": {
    "changes": [
      {"field": "role", "before": "editor", "after": "admin"},
      {"field": "custom_attributes"}
    ]
  }
}
```

```json
{
  "category": "config_change",
  "action": "update",
  "resource_type": "user_group",
  "resource_label": "Operations",
  "metadata": {
    "changes": [{"field": "name", "before": "Ops", "after": "Operations"}]
  }
}
```

> A page of submissions listed through the API looks like this:

```json
{
  "category": "data",
  "action": "view",
  "actor_type": "api_key",
  "resource_type": "submission",
  "form_id": "c2a7e4f1-9b3d-4e60-a8f2-5d1c7b9e0a34",
  "form_key": "Onboarding",
  "metadata": {
    "method": "GET",
    "path": "/api/form/submission/",
    "resource_ids": ["7d0e9b6a-...", "a41c2f83-..."],
    "resource_labels": ["jane@example.com", "joe@example.com"],
    "resource_count": 2
  }
}
```

`metadata` holds detail that depends on the event. These are the keys it can carry:

| Key             | Recorded on                                                              | Description |
|-----------------|--------------------------------------------------------------------------|-------------|
| method, path    | Every event made with an API key, and every `permission_denied` event     | The HTTP method and path of the request, such as `GET` and `/api/form/submission/`. |
| changes         | `config_change` `update` events                                           | One entry per changed field, with the field's name in `field`. See below for which entries also carry `before` and `after`. |
| resource_ids    | Events that touch several records at once                                 | The IDs of every record involved, such as the submissions an API list call returned or a bulk delete removed. At most 1,000 are listed. |
| resource_labels | Submission lists through the API                                          | The user ID of each submission, in the same order as `resource_ids`. |
| resource_count  | Events that carry `resource_ids`                                          | How many records were involved. Never truncated. |

When an event that carries `resource_ids` involves exactly one record, its `resource_id` is filled in too, along with `resource_label` when the event carries `resource_labels`.

**Before and after values.** Values are recorded only for these fields. Every other changed setting, including organization, form and field settings, is listed by name with no values.

| Resource type | Fields recorded with values |
|---------------|-----------------------------|
| account       | `role`, `is_active`, `is_billing_contact`, `is_primary_billing_contact`, every `permission_*` setting, and `user_groups` (the IDs of the groups the member belongs to) |
| user_group    | `name`, `accounts` (the IDs of its members), and the IDs it grants access to: `panel_ids` (forms), `field_ids`, `hub_ids`, `view_ids` and `extraction_ids` |

**Bulk team edits.** Editing several team members at once records one event whose `changes` entries each carry the `resource_id` of the member they apply to. A member's group moves are recorded as one `user_groups` entry listing the group IDs in `added` and `removed`, rather than `before` and `after`. If an edit is too large to record in full, `changes` is left out and `changes_omitted` is `true`; `resource_ids` still lists the members it changed.

**Form builder saves.** Saving a form in the builder records an `update` on `form` whose `changes` entries name the section of the form that was saved (`steps`, `theme`, `logic_rules` or `shared_codes`) in `field`, and the IDs of the entries saved in `ids`. A save that resends the whole theme lists only the theme entries it changed in `ids`, and the ones it removed in `removed`.

### Errors

| Status | Meaning                                                                                                     |
|--------|-------------------------------------------------------------------------------------------------------------|
| 400    | Invalid parameters: an inverted or over-90-day range, an invalid cursor, or a cursor combined with filters. |
| 403    | Audit logging is not enabled for your account (it requires the audit log feature or HIPAA compliance).       |
| 503    | The audit log query failed. Retrying its cursor won't help; start again without a cursor.                    |

# End Users

## List All Users

```python
import requests

url = "https://api.feathery.io/api/user/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/user/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/user/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "id": "alice_smith_submission",
    "created_at": "2020-06-01T00:00:00Z",
    "updated_at": "2020-06-02T00:00:00Z",
    "collaborators": []
  },
  {
    "id": "bob_smith_submission",
    "created_at": "2020-06-03T00:00:00Z",
    "updated_at": "2020-06-04T00:00:00Z",
    "collaborators": [
      {
        "id": "4102d694-615b-4620-b6a1-0d528d319e19",
        "status": "In Progress",
        "invited_emails": [],
        "invited_user_groups": ["Cyber Underwriters"],
        "invited_at": "2026-08-14T09:27:39Z",
        "first_viewed": "2026-08-14T09:47:44Z",
        "first_viewed_by": "adam.an@gmail.com",
        "last_viewed": "2026-08-14T09:47:51Z",
        "completed_at": null,
        "completed_by": null
      }
    ]
  }
]
```

List all of your users in Feathery. A user is equivalent to their form submissions across all forms.

### HTTP Request

`GET https://api.feathery.io/api/user/`

### Request Query Parameters

| Parameter          | Type                | Description                                                                                                        |
|--------------------|---------------------|--------------------------------------------------------------------------------------------------------------------|
| created_after      | Datetime (Optional) | Limit users to after this creation time                                                                            |
| created_before     | Datetime (Optional) | Limit users to before this creation time                                                                           |
| filter_field_id    | String (Optional)   | The ID of a form or hidden field to filter users by.                                                               |
| filter_field_value | String (Optional)   | The value of the field to filter on. Paired with `filter_field_id` to only return users who have this field value. |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter     | Type     | Description                                                                     |
|---------------|----------|----------------------------------------------------------------------------------|
| id            | String   | Your unique user ID                                                             |
| created_at    | Datetime | When this user was created                                                      |
| updated_at    | Datetime | When this user was last updated                                                 |
| collaborators | Array    | The user's collaborator activity. See [Collaborators](#collaborators). `[]` if none. |

## List All Data for a User

```python
import requests

url = "https://api.feathery.io/api/field/?id=alice_smith_submission";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/field/?id=alice_smith_submission" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/field/?id=alice_smith_submission";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "id": "TextField1",
    "type": "text_field",
    "display_text": "What is your name?",
    "value": "Alice Smith",
    "created_at": "2020-06-01T00:00:00Z",
    "updated_at": "2020-06-02T00:00:00Z",
    "value_created_at": "2020-06-03T14:22:10Z",
    "value_updated_at": "2020-06-04T09:15:47Z",
    "internal_id": "50c15c23-7558-4d51-810a-1a02dlf0bf58"
  }
]
```

For a specific user, list all of the field data they submitted

### HTTP Request

`GET https://api.feathery.io/api/field/`

### Request Query Parameters

| Parameter | Type              | Description         |
|-----------|-------------------|---------------------|
| id        | String (Optional) | Your unique user ID |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter    | Type                   | Description                                                                                      |
|--------------|------------------------|--------------------------------------------------------------------------------------------------|
| id           | String                 | Your unique field ID                                                                             |
| hidden       | Boolean                | If true, this is a hidden field. Otherwise, it's a form field.                                   |
| type         | String Enum (Optional) | The [form field type](https://docs.feathery.io/platform/components/fields/button-group#example). |
| display_text | String (Optional)      | Human-friendly text to display for this field                                                    |
| value        | Polymorphic (Optional) | Submitted value of the user whose key was passed in.                                             |
| created_at   | Datetime               | When this field was created                                                                      |
| updated_at   | Datetime               | When this field was last updated                                                                 |
| value_created_at | Datetime or Array (Optional) | When the user's value for this field was first submitted. For repeated and file fields, an array of datetimes aligned with the `value` array. Null if no user was passed in. |
| value_updated_at | Datetime or Array (Optional) | When the user's value for this field was last updated. For repeated and file fields, an array of datetimes aligned with the `value` array. Null if no user was passed in. |
| internal_id  | String                 | Feathery-internal identifier of your field. Always static                                        |

## Get User Form Session

```python
import requests

url = "https://api.feathery.io/api/user/<user_id>/session/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/user/<user_id>/session/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/user/<user_id>/session/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "auth_id": "identity-code",
  "internal_id": "user-id",
  "forms": [
    {
      "current_step_id": "step 1",
      "completed_at": null,
      "name": "My form",
      "track_location": false
    },
    {
      "current_step_id": null,
      "completed_at": "2024-04-17T23:10:45.992617Z",
      "name": "My other form",
      "track_location": false
    }
  ]
}
```

Get form session data for a user, including all forms and their progress

### HTTP Request

`GET https://api.feathery.io/api/user/<user_id>/session/`

### Response Body

The response will be an object with the following parameters.

| Parameter   | Type              | Description                          |
|-------------|-------------------|--------------------------------------|
| auth_id     | String (Optional) | Identity provider ID                 |
| internal_id | String            | Unique User ID                       |
| forms       | Array             | List of forms the user is working on |

Each form object will have the following parameters:

| Parameter       | Type    | Description                                                          |
|-----------------|---------|----------------------------------------------------------------------|
| id              | String  | Form's ID                                                            |
| current_step_id | String  | ID of the step the user most recently visited                        |
| completed_at    | String  | Timestamp of when the user completed the form - null if not complete |
| name            | String  | Name of the form                                                     |
| track_location  | Boolean | Whether the form remembers the user's location                       |

## Get User Events

```python
import requests

url = "https://api.feathery.io/api/user/<user_id>/event/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/user/<user_id>/event/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/user/<user_id>/event/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "form_name": "My form",
    "events": [
      {
        "event": "load",
        "step_id": "step 1",
        "last_received_at": "2024-04-17T23:10:45.992617Z"
      },
      {
        "event": "complete",
        "step_id": "step 1",
        "next_step_id": "step 2",
        "last_received_at": "2024-04-18T23:10:45.992617Z"
      }
    ]
  }
]
```

Get the form events for a user, including when they loaded, completed, or skipped a given step.

<aside class="notice">
If another event of the same type is issued for the same step, it overwrites the older event rather than creating a new one.
</aside>

### HTTP Request

`GET https://api.feathery.io/api/user/<user_id>/event/`

### Response Body

The response will be an array of form objects, each with the following parameters.

| Parameter | Type   | Description                                            |
|-----------|--------|--------------------------------------------------------|
| form_name | String | Name of the form the events belong to                  |
| events    | Array  | The user's events on this form, ordered oldest to newest |

Each event object will have the following parameters:

| Parameter        | Type              | Description                                                                          |
|------------------|-------------------|--------------------------------------------------------------------------------------|
| event            | String            | The event type: `load`, `complete`, or `skip`                                        |
| step_id          | String            | ID of the step the event occurred on                                                 |
| next_step_id     | String (Optional) | ID of the step navigated to. Omitted for `load` events, which have no navigation     |
| last_received_at | Datetime          | When the event was most recently received                                            |

## Create and Fetch a User

```python
import requests

url = "https://api.feathery.io/api/user/";
data = {"id": "alice_smith_submission"}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/user/" \
    -X POST \
    -d "{'id': 'alice_smith_submission'}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/user/";
const data = {id: "alice_smith_submission"}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "sdk_key": "b8629a53-b1ba-49c1-99bc-0117cf12fd98",
  "id": "alice_smith_submission",
  "created_at": "2020-06-03T00:00:00Z",
  "updated_at": "2020-06-04T00:00:00Z"
}
```

Create, update, or retrieve the information of a specific user.

If the user corresponding to the ID you specify doesn't exist, they'll be created
based on the request body parameters. Otherwise, the user will be updated based
on those parameters.

The user SDK key will also be returned, which can be used for authenticating
the React library for displaying forms.

### HTTP Request

`POST https://api.feathery.io/api/user/`

### Body Parameters

| Parameter | Type   | Description         |
|-----------|--------|---------------------|
| id        | String | Your unique user ID |

### Response Body

| Parameter  | Type     | Description                     |
|------------|----------|---------------------------------|
| sdk_key    | String   | This user's SDK key             |
| id         | String   | Your unique user ID             |
| created_at | Datetime | When this user was created      |
| updated_at | Datetime | When this user was last updated |

## Delete a User

```python
import requests

url = "https://api.feathery.io/api/user/alice_smith_submission/";
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.delete(url, headers=headers)
print(result.status_code)
```

```shell
curl "https://api.feathery.io/api/user/alice_smith_submission/" \
    -X DELETE \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/user/alice_smith_submission/";
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = { headers, method: 'DELETE' };
fetch(url, options).then((response) => console.log(response.status))
```

> The above command does not return a response body

Delete a specific user.

### HTTP Request

`DELETE https://api.feathery.io/api/user/<id>/`

### URL Parameters

| Parameter | Description                  |
|-----------|------------------------------|
| id        | The ID of the user to delete |

# Data Hubs

Data hubs are shared databases that all of your workflows can read from and write to. The Data Hub API lets you create, read, update, and delete hub entries programmatically. These endpoints require the Business plan.

### Relation Fields

A relation field links records of one hub to records of another, for example a `household` field on a Clients hub linking to records of a Households hub. Relations are created in pairs, one field on each hub, so a link made from either side shows on both. A side is single (each record links at most one record) or many.

Relation values are kept beside a record's `data`, under `relations`, both when you read and when you write. A relation field's key inside `data` is refused with a 400.

When reading, each relation field maps to an object with the following parameters.

| Parameter | Type   | Description                                                                                                         |
|-----------|--------|---------------------------------------------------------------------------------------------------------------------|
| items     | Array  | The first 25 linked records, oldest link first. Each has the record's `id`, its `label`, and `data` when you asked for linked columns. |
| count     | Number | How many records are linked in total, which can be more than the listed `items`.                                    |

A record's `label` is the linked hub's display field, otherwise its first field that isn't a file or relation, otherwise `"Untitled"`. Links to unverified records aren't shown or counted.

To read a column of the linked records, name it as `<relation>.<column>` in `fields`, for example `household.city`. Each listed item then carries a `data` object with those columns. A path goes one link deep, can't read a linked file or relation column, and one read can ask for at most 10 of them.

### File Fields

A file field holds a list of file objects. Each has an `id`, a `name`, a `path` and a `url` you can download it from. For a file Feathery stores, the `url` expires 5 minutes after it's returned, so read the entry again rather than storing it. A file added as an outside link keeps its own `url`, which doesn't expire.

When you write a file field, send the field's full list. Files you keep are identified by their `id` alone, and a file you leave out is removed from that field. You can also add a link to a file hosted elsewhere as `{"url": "https://...", "path": "...", "name": "..."}`. An `id` that isn't already in that field is refused.

### Hub Association Object

```json
{
  "hub_id": "<HUB ID>",
  "entry_id": "<ENTRY ID>",
  "field": "documents"
}
```

[Extract Data from Documents](#extract-data-from-documents) and [Fill or Sign a Document Template](#fill-or-sign-a-document-template) accept a `hub_association`, which files the documents they produce into a data hub record. The record must belong to the mode (Live/Test) of your API key.

| Parameter | Type                    | Description                                                                                                                                                                         |
|-----------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| hub_id    | UUID                    | The ID of the data hub.                                                                                                                                                             |
| entry_id  | UUID                    | The ID of the hub record to file into. On a hub with unverified data enabled, this can be an unverified record.                                                                     |
| field     | String (Optional)       | The key or ID of the file field to file into. Required when the hub has more than one file field. Send `null` to attach the files to the record itself rather than to a file field. |
| label     | String (Optional)       | The name the filed documents show under on this record, up to 255 characters.                                                                                                      |
| tags      | String\[\] (Optional)   | Up to 50 tags to add to the filed documents.                                                                                                                                       |

An association that doesn't resolve is rejected with a 400 before anything is produced, with the reason under `hub_association`, for example `{"hub_association": "Unknown hub entry"}`. That happens when the hub or record doesn't exist in your account and mode, `field` isn't one of the hub's file fields, `field` is left out on a hub with several file fields or none, or `label` or `tags` are malformed.

## Perform a Hub Entry Action

```python
import requests

url = "https://api.feathery.io/api/data-hub/<hub_id>/action/";
data = {
  "operation": "create",
  "data": {
    "name": "Alice",
    "age": 25
  }
}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.post(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/data-hub/<hub_id>/action/" \
    -X POST \
    -d "{\"operation\": \"create\", \"data\": {\"name\": \"Alice\", \"age\": 25}}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/data-hub/<hub_id>/action/";
const data = {
  operation: "create",
  data: {
    name: "Alice",
    age: 25
  }
};
const options = {
  method: "POST",
  headers: {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
  },
  body: JSON.stringify(data)
};
fetch(url, options)
  .then((response) => response.json())
  .then(result => console.log(result));
```

> Example response for `create` and `update` (201/200):

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "data": {
    "name": "Alice",
    "age": 25
  }
}
```

> Example response for `get` without `entry_id` (200):

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "data": {
      "name": "Alice",
      "age": 25
    }
  }
]
```

> Example response for `get` with `entry_id` (200):

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "data": {
    "name": "Alice",
    "age": 25
  }
}
```

> `delete` with `entry_id` returns 204 No Content with no body. `delete` with `where` returns 200 with `{"deleted": <n>}`.

> Example `create` that links the new entry to a household record:

```json
{
  "operation": "create",
  "data": {"name": "Alice"},
  "relations": {"household": ["c3d4e5f6-a7b8-9012-cdef-345678901234"]}
}
```

> Example `get` filtered and sorted by a linked record's column, returning that column:

```json
{
  "operation": "get",
  "fields": ["name", "household.city"],
  "where": [{"field_id": "household.state", "operator": "equals", "value": "CA"}],
  "sort": "household.city",
  "sort_direction": "asc",
  "limit": 100
}
```

> Its response (200):

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "data": {"name": "Alice"},
    "relations": {
      "household": {
        "items": [
          {
            "id": "c3d4e5f6-a7b8-9012-cdef-345678901234",
            "label": "Smith Household",
            "data": {"city": "San Diego"}
          }
        ],
        "count": 1
      }
    }
  }
]
```

Create, retrieve, update, or delete entries in a data hub.

### HTTP Request

`POST https://api.feathery.io/api/data-hub/<hub_id>/action/`

### Request Body Parameters

| Parameter  | Type                                            | Description                                                                                                  |
|------------|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| operation  | 'create' &#124; 'get' &#124; 'update' &#124; 'delete' | The action to perform on hub entries.                                                                  |
| data       | Object (Optional)                               | A mapping of hub field keys to values. Used as the entry data for `create`/`update`, or as filter criteria for `get`. Relation fields go in `relations` instead. See [File Fields](#file-fields) for writing a file field. |
| relations  | Object (Optional)                               | For `create` and `update`. A mapping of relation field keys to the records to link, described below.        |
| entry_id   | UUID (Optional)                                 | The ID of an existing entry. Required for `update` and `delete` unless `where` is sent. If provided for `get`, returns that single entry. |
| where      | Object\[\] (Optional)                           | For `get`, `update` and `delete`, instead of `entry_id`. Conditions an entry must all match, described below. An `update` or `delete` with `where` returns the number of entries it changed, as `{"updated": <n>}` or `{"deleted": <n>}`. |
| fields     | String\[\] (Optional)                           | For `get` only. A list of field keys to include in the response. If omitted, all fields are returned. Name a relation field to get its links, or `<relation>.<column>` to also get that column of each linked record. Keys that don't match a field are ignored. |
| sort       | String (Optional)                               | For `get` only. A field key, or `<relation>.<column>` to sort by a linked record's column. Entries without a value come last. |
| sort_direction | 'asc' &#124; 'desc' (Optional)              | For `get` only. Defaults to `asc`.                                                                           |
| limit      | Number (Optional)                               | For `get` only. Return at most this many entries, from 1 to 1,000. With no `sort`, the newest entries are returned first. |

Without `sort` or `limit`, `get` returns every matching entry in no particular order.

#### Relation values

Each key of `relations` is a relation field, and its value is one of the following.

| Value                                     | Effect                                                                 |
|-------------------------------------------|------------------------------------------------------------------------|
| `["<record id>", ...]`                    | Replaces the entry's links with these records.                         |
| `{"add": [...], "remove": [...]}`         | Links and unlinks these records, leaving its other links as they are.  |
| `[]` or `null`                            | Removes every link.                                                    |

A request can add up to 1,000 records per relation field. Linked records must be verified records of the related hub in the same mode. An `update` with `relations` must target exactly one entry. `create` and `update` return the entry's `data` without its relations.

#### Where conditions

Each condition is either `{"entry_id": "<ID>"}`, or `{"field_id": "<field key>", "operator": "<operator>", "value": <value>}` on a column. With no `operator`, the value must match the stored value exactly: case-sensitive and not converted to the column's type. An explicit `equals` compares the value converted to the column's type, and ignores case on text.

| Operator                                                                     | Supported on                       |
|------------------------------------------------------------------------------|------------------------------------|
| `equals`, `not_equals`                                                       | Every column except files and relations |
| `in`, `not_in` (the value is a non-empty list)                               | Text, number and date columns      |
| `greater_than`, `greater_than_or_equal`, `less_than`, `less_than_or_equal`   | Number and date columns            |
| `contains`, `not_contains`, `starts_with`, `ends_with`                       | Text columns                       |
| `is_empty`, `is_filled` (no value)                                           | Every column                       |
| `contains` (one record ID), `in` (a list of record IDs)                      | Relation fields                    |

A relation field matches its links: `contains` finds entries linked to that record, `in` entries linked to any of those records, and `is_empty` entries with no links.

`field_id` can also be `<relation>.<column>` to match on a linked record's column, using that column's operators. Conditions through the same relation must all match one linked record. A negative condition (`not_equals`, `not_contains`, `not_in` or `is_empty`) through a relation matches entries with no linked record matching its positive form, which includes entries with no links.

### Response Body

| Operation | Status | Response                                                                 |
|-----------|--------|--------------------------------------------------------------------------|
| create    | 201    | Entry object with `id` and `data`                                        |
| get       | 200    | Single entry object (when `entry_id` provided) or array of entry objects |
| update    | 200    | Updated entry object with `id` and `data`                                |
| delete    | 204 / 200 | No content with `entry_id`; `{"deleted": <n>}` with `where`           |

Each entry object contains the following parameters.

| Parameter | Type   | Description                                        |
|-----------|--------|----------------------------------------------------|
| id        | UUID   | The unique identifier of the hub entry             |
| data      | Object | A mapping of hub field keys to their stored values |
| relations | Object | For `get`, when `fields` names a relation field or a `<relation>.<column>` path. A mapping of those relation field keys to their [relation values](#relation-fields). |

### Errors

Errors return a 400. Some of those that relation fields add:

| Error                                                                               | Meaning                                                                                                   |
|-------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| `` `<key>` is a relation; send its value in `relations` ``                          | A relation field was sent inside `data`.                                                                  |
| `` `<key>`: record <id> not found ``                                                | A record to link isn't in the related hub, or is in the other mode.                                      |
| `` `<key>` links at most one record ``                                              | More than one record was linked through a single side.                                                   |
| `Relation fields can only be set on one entry at a time`                            | An `update` with `relations` matched more than one entry.                                                 |
| `Missing required fields: <key>`                                                    | A new entry was created without a link through a required relation field.                                 |
| `` '<relation>' links many records, so it can't sort by one of them ``              | `sort` named a column through a relation whose side holds many records.                                   |
| `Filter the list to 10,000 records or fewer to sort by a linked record`             | `sort` named a `<relation>.<column>` path and more than 10,000 entries matched. Narrow `where` first. Returned as `[{"message": ..., "code": "linked_sort_needs_narrowing"}]`. |
| `A read can ask for at most 10 linked columns`                                      | `fields` named more than 10 `<relation>.<column>` paths.                                                  |

## List Hub Entries

```python
import requests

url = "https://api.feathery.io/api/data-hub/<hub_id>/entry/";
headers = {"Authorization": "Token <API KEY>"}
params = {"fields": "name,household,household.city", "page_size": 100}
result = requests.get(url, params=params, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/data-hub/<hub_id>/entry/?fields=name,household,household.city&page_size=100" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/data-hub/<hub_id>/entry/?fields=name,household,household.city&page_size=100";
const headers = { Authorization: "Token <API KEY>" };
fetch(url, { headers })
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "total_pages": 1,
  "current_page": 1,
  "results": [
    {
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "verified": true,
      "data": {"name": "Alice"},
      "relations": {
        "household": {
          "items": [
            {
              "id": "c3d4e5f6-a7b8-9012-cdef-345678901234",
              "label": "Smith Household",
              "data": {"city": "San Diego"}
            }
          ],
          "count": 1
        }
      },
      "created_at": "2026-11-02T18:12:05Z",
      "updated_at": "2026-11-03T09:40:11Z",
      "relations_updated_at": "2026-11-04T14:02:37Z"
    }
  ]
}
```

List a page of a data hub's entries in the mode (Live/Test) of your API key.

To sync changes, pass the time of your last sync as `updated_after` and walk the pages in the default order. `updated_after` and `updated_before` match an entry when its data or its links changed. A link made from the other hub's side only changes the record it was written on, so to catch every link, read both hubs.

### HTTP Request

`GET https://api.feathery.io/api/data-hub/<hub_id>/entry/`

### Request Query Parameters

| Parameter      | Type                  | Description                                                                                                                                                                                   |
|----------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| fields         | String (Optional)     | Comma-separated field keys to return. If omitted, every field and relation field is returned. Can include up to 10 `<relation>.<column>` paths, which add that column of each linked record. |
| filter         | JSON (Optional)       | A stringified JSON object of field keys to values. Only entries whose fields exactly equal those values are returned. Relation fields can't be filtered here.                                |
| verification   | String (Optional)     | `verified` (default), `unverified` or `all`.                                                                                                                                                  |
| updated_after  | Datetime (Optional)   | Only return entries whose data or links changed at or after this time.                                                                                                                        |
| updated_before | Datetime (Optional)   | Only return entries whose data or links changed at or before this time.                                                                                                                       |
| sort           | String (Optional)     | `created_at` or `updated_at`, where `updated_at` is the last time the entry's data or links changed. Defaults to `updated_at` when `updated_after` or `updated_before` is sent, otherwise `created_at`. |
| sort_direction | String (Optional)     | `ascending` or `descending`. Defaults to `ascending` when `updated_after` or `updated_before` is sent, otherwise `descending`.                                                               |
| page           | Number (Optional)     | The page to return. Defaults to 1.                                                                                                                                                            |
| page_size      | Number (Optional)     | Entries per page. Defaults to 50, at most 100.                                                                                                                                                |

### Response Body

| Parameter    | Type        | Description                                                    |
|--------------|-------------|----------------------------------------------------------------|
| count        | Number      | The exact number of entries that match, across all pages.      |
| next         | URL or null | A URL to the next page of results, or null.                    |
| previous     | URL or null | A URL to the previous page of results, or null.                |
| total_pages  | Number      | Total number of pages to get all of the entries.               |
| current_page | Number      | The current page number.                                       |
| results      | Array       | An array of entry objects.                                     |

Each entry object contains the following parameters.

| Parameter            | Type             | Description                                                                                         |
|----------------------|------------------|-----------------------------------------------------------------------------------------------------|
| id                   | UUID             | The unique identifier of the hub entry.                                                             |
| verified             | Boolean          | Whether the entry is verified.                                                                      |
| data                 | Object           | A mapping of hub field keys to their stored values.                                                 |
| relations            | Object           | A mapping of relation field keys to their [relation values](#relation-fields).                      |
| created_at           | Datetime         | When the entry was created.                                                                         |
| updated_at           | Datetime         | When the entry's data last changed.                                                                 |
| relations_updated_at | Datetime or null | When a link was last made or removed on this entry, or null if never.                               |

Errors return a 400, for example when `fields` or `filter` names a key the hub doesn't have, `filter` names a relation field, or `fields` asks for more than 10 linked columns or a path that doesn't reach a linked record's column.

# Workspaces

### Workspace Object

| Parameter              | Type                                                                                                                                                                           | Description                                                                                                                                                                                                                                                           |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id                     | UUID                                                                                                                                                                           | Your unique workspace ID                                                                                                                                                                                                                                              |
| name                   | String                                                                                                                                                                         | The human-readable name of the workspace, e.g. "Company 1"                                                                                                                                                                                                            |
| logo                   | URL                                                                                                                                                                            | A URL to the logo to display in this workspace                                                                                                                                                                                                                        |
| brand_url              | URL                                                                                                                                                                            | A link to the brand website                                                                                                                                                                                                                                           |
| brand_favicon          | URL                                                                                                                                                                            | A link to the brand favicon to display                                                                                                                                                                                                                                |
| brand_name             | String                                                                                                                                                                         | The name of the white label brand                                                                                                                                                                                                                                     |
| brand_primary_color    | Hex Color                                                                                                                                                                      | 6-digit hex code of the primary color of the brand                                                                                                                                                                                                                    |
| brand_secondary_color  | Hex Color                                                                                                                                                                      | 6-digit hex code of the secondary color of the brand                                                                                                                                                                                                                  |
| features               | Object                                                                                                                                                                         | Key-value pairs of account features. Available options are `live_forms` (# of live forms available), `submissions` (# of submissions available in current cycle), `cycle_interval` (`month` or `year` for billing tracking), and `ab_testing` (is AB testing enabled) |
| disabled_global_tabs   | ('themes' &#124; 'ab_tests' &#124; 'all_users')[]                                                                                                                              | Hide specific tabs from the global workspace dashboard.                                                                                                                                                                                                               |
| disabled_form_tabs     | ('flow' &#124; 'logic' &#124; 'api_connectors' &#124; 'integrations' &#124; 'results' &#124; 'settings')[]                                                                     | Hide specific tabs from the form editor.                                                                                                                                                                                                                              |
| disabled_form_settings | ('form_properties' &#124; 'form_behavior' &#124; 'user_tracking' &#124; 'data_tracking' &#124; 'seo' &#124; 'international_support' &#124; 'form_promotion' &#124; 'delete')[] | Hide specific tabs from form settings.                                                                                                                                                                                                                                |
| disabled_form_elements | ElementType[]                                                                                                                                                                  | Hide specific elements from the form designer element selector. Element type enums can be found [here](https://docs.feathery.io/platform/build-forms/elements).                                                                                                       |
| enabled_integrations   | String[]                                                                                                                                                                       | Only enable specific form integrations for the workspace. Specify a list of integration types to enable.                                                                                                                                                              |
| metadata               | Object                                                                                                                                                                         | Key-value pairs of arbitrary metadata to configure and identify this workspace                                                                                                                                                                                        |
| accounts               | {id: string; email: string; role: string}[]                                                                                                                                    | A list of accounts in this workspace                                                                                                                                                                                                                                  |
| test                   | Boolean                                                                                                                                                                        | Is this a test workspace (created via test API key)                                                                                                                                                                                                                   |
| created_at             | Datetime                                                                                                                                                                       | When this workspace was created                                                                                                                                                                                                                                       |

## List All Workspaces

```python
import requests

url = "https://api.feathery.io/api/workspace/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/workspace/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
[
  {
    "id": "<WORKSPACE UUID>",
    "name": "Workspace 1",
    "logo": "https://url-to-logo.com",
    "brand_url": "https://feathery.io",
    "brand_favicon": "https://feathery.io/favicon.ico",
    "brand_name": "Brand 1",
    "brand_primary_color": "FFFFFF",
    "brand_secondary_color": "FFFFFF",
    "features": {},
    "disabled_global_tabs": [],
    "disabled_form_tabs": [],
    "disabled_form_settings": [],
    "disabled_form_elements": [],
    "enabled_integrations": [],
    "metadata": {"tag1": "value"},
    "accounts": [{"email": "user@mail.com", "role": "admin"}],
    "created_at": "2020-06-01T00:00:00+00:00"
  }
]
```

List all of the Feathery workspaces connected to your main account. This is only available for Feathery's white label product. If querying with the test API key, will only return test workspaces.

### HTTP Request

`GET https://api.feathery.io/api/workspace/`

### Request Query Parameters
| Parameter       | Type               | Description                                                               |
|-----------------|--------------------|---------------------------------------------------------------------------|
| submission_data | Boolean (Optional) | If set to true, each workspace's submission data will be fetched as well. |

### Response Body

The response will be an array of workspace objects with the following parameters.

| Parameter                             | Type                  | Description                                                                                                           |
|---------------------------------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------|
| [Workspace Object](#workspace-object) |                       | Parameters from the Workspace Object definition                                                                       |
| submission_cycle_interval             | 'month' &#124; 'year' | The billing cycle interval                                                                                            |
| submissions_this_cycle                | Number (Optional)     | If submission_data is requested, the number of submissions in the workspace on the current billing cycle is returned. |
| submission_usage_this_cycle           | Number (Optional)     | If submission data is requested, the percentage of the current cycle's submissions that have been used.               |
| submission_cycle_start                | Date (Optional)       | If submission data is requested, the start date of the most recent billing cycle                                      |

## Create a Workspace

```python
import requests

url = "https://api.feathery.io/api/workspace/";
data = {"name": "New Workspace"}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/" \
    -X POST \
    -d "{'name': 'New Workspace'}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/workspace/";
const data = {name: "New Workspace"}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
  {
  "id": "<WORKSPACE UUID>",
  "name": "Workspace 1",
  "logo": "https://url-to-logo.com",
  "brand_url": "https://feathery.io",
  "brand_favicon": "https://feathery.io/favicon.ico",
  "brand_name": "Brand 1",
  "brand_primary_color": "FFFFFF",
  "brand_secondary_color": "FFFFFF",
  "features": {},
  "disabled_global_tabs": [],
  "disabled_form_tabs": [],
  "disabled_form_settings": [],
  "disabled_form_elements": [],
  "enabled_integrations": [],
  "metadata": {"tag1": "value"},
  "accounts": [{"email": "user@mail.com", "role": "admin"}],
  "created_at": "2020-06-01T00:00:00+00:00"
}
```

Create a new workspace connected to your main account. If querying with the test API key, will create a test workspace.

### HTTP Request

`POST https://api.feathery.io/api/workspace/`

### Body Parameters

| Parameter              | Type                                                                                                                                                                                        | Description                                                                                                                                                                                                                                                           |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name                   | String                                                                                                                                                                                      | The human-readable name of the workspace, e.g. "Company 1"                                                                                                                                                                                                            |
| logo                   | URL (Optional)                                                                                                                                                                              | A URL to the logo to display in this workspace                                                                                                                                                                                                                        |
| brand_url              | URL (Optional)                                                                                                                                                                              | A link to the brand website                                                                                                                                                                                                                                           |
| brand_favicon          | URL (Optional)                                                                                                                                                                              | A link to the brand favicon to display                                                                                                                                                                                                                                |
| brand_name             | String (Optional)                                                                                                                                                                           | The name of the white label brand                                                                                                                                                                                                                                     |
| brand_primary_color    | Hex Color (Optional)                                                                                                                                                                        | 6-digit hex code of the primary color of the brand                                                                                                                                                                                                                    |
| brand_secondary_color  | Hex Color (Optional)                                                                                                                                                                        | 6-digit hex code of the secondary color of the brand                                                                                                                                                                                                                  |
| features               | Object (Optional)                                                                                                                                                                           | Key-value pairs of account features. Available options are `live_forms` (# of live forms available), `submissions` (# of submissions available in current cycle), `cycle_interval` (`month` or `year` for billing tracking), and `ab_testing` (is AB testing enabled) |
| disabled_global_tabs   | ('themes' &#124; 'ab_tests' &#124; 'all_users')\[\] (Optional)                                                                                                                              | Hide specific tabs from the global workspace dashboard.                                                                                                                                                                                                               |
| disabled_form_tabs     | ('flow' &#124; 'integrations' &#124; 'results' &#124; 'settings')\[\] (Optional)                                                                                                            | Hide specific tabs from the form editor.                                                                                                                                                                                                                              |
| disabled_form_settings | ('form_properties' &#124; 'form_behavior' &#124; 'user_tracking' &#124; 'data_tracking' &#124; 'seo' &#124; 'international_support' &#124; 'form_promotion' &#124; 'delete')\[\] (Optional) | Hide specific tabs from form settings.                                                                                                                                                                                                                                |
| disabled_form_elements | ElementType\[\] (Optional)                                                                                                                                                                  | Hide specific elements from the form designer element selector. Element type enums can be found [here](https://docs.feathery.io/platform/build-forms/elements).                                                                                                       |
| enabled_integrations   | String\[\]                                                                                                                                                                                  | Only enable specific form integrations for the workspace. Specify a list of integration types to enable.                                                                                                                                                              |
| metadata               | Object (Optional)                                                                                                                                                                           | Key-value pairs of arbitrary metadata to configure and identify this workspace                                                                                                                                                                                        |

### Response Body
| Parameter                             | Type | Description                                     |
|---------------------------------------|------|-------------------------------------------------|
| [Workspace Object](#workspace-object) |      | Parameters from the Workspace Object definition |

## Retrieve a Workspace

```python
import requests

url = "https://api.feathery.io/api/workspace/<workspace_id>/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/<workspace_id>/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/workspace/<workspace_id>/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "id": "<WORKSPACE UUID>",
  "name": "Workspace 1",
  "logo": "https://url-to-logo.com",
  "brand_url": "https://feathery.io",
  "brand_favicon": "https://feathery.io/favicon.ico",
  "brand_name": "Brand 1",
  "brand_primary_color": "FFFFFF",
  "brand_secondary_color": "FFFFFF",
  "features": {},
  "disabled_global_tabs": [],
  "disabled_form_tabs": [],
  "disabled_form_settings": [],
  "disabled_form_elements": [],
  "enabled_integrations": [],
  "metadata": {"tag1": "value"},
  "live_api_key": "<LIVE API KEY>",
  "test_api_key": "<TEST API KEY>",
  "live_sdk_key": "<LIVE SDK KEY>",
  "test_sdk_key": "<TEST SDK KEY>",
  "accounts": [{"email": "user@mail.com", "role": "admin"}],
  "created_at": "2020-06-01T00:00:00+00:00"
}
```

Retrieve a specific Feathery workspace connected to your main account, including its API keys. This is only available for Feathery's white label product. If querying with the test API key, will only return test API keys.

### HTTP Request

`GET https://api.feathery.io/api/workspace/<workspace_id>/`

### URL Parameters

| Parameter    | Description                         |
|--------------|-------------------------------------|
| workspace_id | The ID of the workspace to retrieve |

### Request Query Parameters
| Parameter       | Type               | Description                                                               |
|-----------------|--------------------|---------------------------------------------------------------------------|
| submission_data | Boolean (Optional) | If set to true, each workspace's submission data will be fetched as well. |

### Response Body

The response will be an array of objects with the following parameters.

| Parameter                             | Type                  | Description                                                                                                           |
|---------------------------------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------|
| [Workspace Object](#workspace-object) |                       | Parameters from the Workspace Object definition                                                                       |
| live_api_key                          | String                | The live API key of the workspace which can be used to call APIs on its behalf.                                       |
| test_api_key                          | String                | The test API key of the workspace which can be used to call APIs on its behalf.                                       |
| live_sdk_key                          | String                | The live SDK key of the workspace which can be used to embed workspace forms.                                         |
| test_sdk_key                          | String                | The test SDK key of the workspace which can be used to embed workspace forms.                                         |
| submission_cycle_interval             | 'month' &#124; 'year' | The billing cycle interval                                                                                            |
| submissions_this_cycle                | Number (Optional)     | If submission_data is requested, the number of submissions in the workspace on the current billing cycle is returned. |
| submission_usage_this_cycle           | Number (Optional)     | If submission data is requested, the percentage of the current cycle's submissions that have been used.               |
| submission_cycle_start                | Date (Optional)       | If submission data is requested, the start date of the most recent billing cycle                                      |

## Update a Workspace

```python
import requests

url = "https://api.feathery.io/api/workspace/<workspace_id>/";
data = {"brand_url": "https://feathery.io"}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.patch(url, json=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/<workspace_id>/" \
    -X PATCH \
    -d "{'brand_url': 'https://feathery.io'}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/workspace/<workspace_id>/";
const data = {brand_url: "https://feathery.io"}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'PATCH',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
  {
  "id": "<WORKSPACE UUID>",
  "name": "Workspace 1",
  "logo": "https://url-to-logo.com",
  "brand_url": "https://feathery.io",
  "brand_favicon": "https://feathery.io/favicon.ico",
  "brand_name": "Brand 1",
  "brand_primary_color": "FFFFFF",
  "brand_secondary_color": "FFFFFF",
  "features": {},
  "disabled_global_tabs": [],
  "disabled_form_tabs": [],
  "disabled_form_settings": [],
  "disabled_form_elements": [],
  "enabled_integrations": [],
  "metadata": {"tag1": "value"},
  "accounts": [{"email": "user@mail.com", "role": "admin"}],
  "created_at": "2020-06-01T00:00:00+00:00"
}
```

Update an existing workspace connected to your main account.

### HTTP Request

`PATCH https://api.feathery.io/api/workspace/<workspace_id>/`

### URL Parameters

| Parameter    | Description                       |
|--------------|-----------------------------------|
| workspace_id | The ID of the workspace to update |

### Body Parameters

| Parameter              | Type                                                                                                                                                                | Description                                                                                                                                                                                                                                                           |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name                   | String (Optional)                                                                                                                                                   | The human-readable name of the workspace, e.g. "Company 1"                                                                                                                                                                                                            |
| logo                   | URL (Optional)                                                                                                                                                      | A URL to the logo to display in this workspace                                                                                                                                                                                                                        |
| brand_url              | URL (Optional)                                                                                                                                                      | A link to the brand website                                                                                                                                                                                                                                           |
| brand_favicon          | URL (Optional)                                                                                                                                                      | A link to the brand favicon to display                                                                                                                                                                                                                                |
| brand_name             | String (Optional)                                                                                                                                                   | The name of the white label brand                                                                                                                                                                                                                                     |
| brand_primary_color    | Hex Color (Optional)                                                                                                                                                | 6-digit hex code of the primary color of the brand                                                                                                                                                                                                                    |
| brand_secondary_color  | Hex Color (Optional)                                                                                                                                                | 6-digit hex code of the secondary color of the brand                                                                                                                                                                                                                  |
| features               | Object (Optional)                                                                                                                                                   | Key-value pairs of account features. Available options are `live_forms` (# of live forms available), `submissions` (# of submissions available in current cycle), `cycle_interval` (`month` or `year` for billing tracking), and `ab_testing` (is AB testing enabled) |
| disabled_global_tabs   | ('themes' &#124; 'ab_tests' &#124; 'all_users')\[\] (Optional)                                                                                                      | Hide specific tabs from the global workspace dashboard.                                                                                                                                                                                                               |
| disabled_form_tabs     | ('flow' &#124; 'integrations' &#124; 'results' &#124; 'settings')\[\] (Optional)                                                                                    | Hide specific tabs from the form editor.                                                                                                                                                                                                                              |
| disabled_form_settings | ('form_properties' &#124; 'form_behavior' &#124; 'user_tracking' &#124; 'data_tracking' &#124; 'seo' &#124; 'international_support' &#124; 'delete')\[\] (Optional) | Hide specific tabs from form settings.                                                                                                                                                                                                                                |
| disabled_form_elements | ElementType\[\] (Optional)                                                                                                                                          | Hide specific elements from the form designer element selector. Element type enums can be found [here](https://docs.feathery.io/platform/build-forms/elements).                                                                                                       |
| enabled_integrations   | String\[\]                                                                                                                                                          | Only enable specific form integrations for the workspace. Specify a list of integration types to enable.                                                                                                                                                              |
| metadata               | Object (Optional)                                                                                                                                                   | Key-value pairs of arbitrary metadata to configure and identify this workspace                                                                                                                                                                                        |

### Response Body
| Parameter                             | Type | Description                                     |
|---------------------------------------|------|-------------------------------------------------|
| [Workspace Object](#workspace-object) |      | Parameters from the Workspace Object definition |

## Delete a Workspace

```python
import requests

url = "https://api.feathery.io/api/workspace/<workspace_id>/";
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.delete(url, headers=headers)
print(result.status_code)
```

```shell
curl "https://api.feathery.io/api/workspace/<workspace_id>/" \
    -X DELETE \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/workspace/<workspace_id>/";
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = { headers, method: 'DELETE' };
fetch(url, options).then((response) => console.log(response.status))
```

> The above command does not return a response body

Delete a workspace connected to your main Feathery account.

### HTTP Request

`DELETE https://api.feathery.io/api/workspace/<workspace_id>/`

### URL Parameters

| Parameter    | Description                       |
|--------------|-----------------------------------|
| workspace_id | The ID of the workspace to delete |

## Generate a Workspace Login Token

```python
import requests

url = "https://api.feathery.io/api/workspace/<workspace_id>/auth/";
data = {"account_id": "<ACCOUNT_ID>"}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/<workspace_id>/auth/" \
    -X POST \
    -d "{'account_id': '<ACCOUNT_ID>'}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/workspace/<workspace_id>/auth/";
const data = {account_id: "<ACCOUNT_ID>"}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "account_id": "<ACCOUNT ID>",
  "token": "<JWT TOKEN>"
}
```

Generate a login JWT token corresponding to an account in one of your workspaces.
This token can be used to automatically log the user into the Feathery application.

### HTTP Request

`POST https://api.feathery.io/api/workspace/<workspace_id>/auth/`

### URL Parameters

| Parameter    | Description                                                |
|--------------|------------------------------------------------------------|
| workspace_id | The ID of the workspace that the account token belongs to. |

### Body Parameters

| Parameter  | Type          | Description                                                 |
|------------|---------------|-------------------------------------------------------------|
| account_id | String (UUID) | The unique ID of the account to generate a login token for. |

### Response Body
| Parameter  | Type          | Description                                                                                   |
|------------|---------------|-----------------------------------------------------------------------------------------------|
| account_id | String (UUID) | The unique ID of the account                                                                  |
| token      | String        | A JWT token that can be passed to the Feathery dashboard to automatically log the account in. |

## Populate Workspace with Template Form

```python
import requests

url = "https://api.feathery.io/api/workspace/<workspace_id>/create-template-form/";
data = {"template_id": "<TEMPLATE ID>", "form_name": "My new form"}
headers = {
    "Authorization": "Token <API KEY>",
    "Content-Type": "application/json",
}
result = requests.post(url, data=data, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/<workspace_id>/create-template-form/" \
    -X POST \
    -d "{'template_id': '<TEMPLATE_ID>', 'form_name': 'My new form'}" \
    -H "Authorization: Token <API KEY>" \
    -H "Content-Type: application/json"
```

```javascript
const url = "https://api.feathery.io/api/workspace/<workspace_id>/create-template-form/";
const data = {template_id: "<TEMPLATE_ID>", form_name: 'My new form'}
const headers = {
    Authorization: "Token <API KEY>",
    "Content-Type": "application/json"
};
const options = {
    headers, 
    method: 'POST',
    body: JSON.stringify(data)
};
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

Create a form in your workspace from one of your admin account forms or [custom templates](https://docs.feathery.io/platform/white-label-feathery/offer-custom-form-templates).

### HTTP Request

`POST https://api.feathery.io/api/workspace/<workspace_id>/create-template-form/`

### URL Parameters

| Parameter    | Description                                    |
|--------------|------------------------------------------------|
| workspace_id | The ID of the workspace to create the form in. |

### Body Parameters

| Parameter   | Type          | Description                                               |
|-------------|---------------|-----------------------------------------------------------|
| form_name   | String        | The name of the new form to create.                       |
| template_id | String (UUID) | The ID of the form template to populate in the workspace. |

### Response Body

The response will be an object containing the following parameters.

| Parameter   | Type   | Description                               |
|-------------|--------|-------------------------------------------|
| id          | String | The form ID                               |
| name        | String | The form name                             |
| internal_id | UUID   | Feathery-specific identifier for the form |

## Workspace Form Report

```python
import requests

url = "https://api.feathery.io/api/workspace/report/form/";
headers = {"Authorization": "Token <API KEY>"}
result = requests.get(url, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/report/form/" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/workspace/report/form/";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "total_pages": 1,
  "current_page": 1,
  "results": [
    {
      "id": "<WORKSPACE ID>",
      "name": "Workspace 1",
      "created_at": "2020-06-01T00:00:00Z",
      "forms": [
        { "id": "my-form", "name": "my_form", "active": true, "step_count": 3 }
      ],
      "form_field_stats": {
        "text_field": { "form_count": 5, "field_count": 12 },
        "email": { "form_count": 3, "field_count": 3 },
        "my_custom_type": { "form_count": 2, "field_count": 4 }
      }
    }
  ],
  "field_types": ["email", "integer_field", "text_field"]
}
```

Paginated report of all child workspaces, each with a list of their forms and per-field-type usage stats. Also returns `field_types`, the full list of standard field type values. This is only available for Feathery's white label product. If querying with the test API key, only test workspaces are returned.

### HTTP Request

`GET https://api.feathery.io/api/workspace/report/form/`

### Request Query Parameters

| Parameter | Type               | Description                                  |
|-----------|--------------------|----------------------------------------------|
| page      | Integer (Optional) | Page number. Defaults to 1.                  |
| page_size | Integer (Optional) | Results per page. Defaults to 50, max 100.   |

### Response Body

The response is a paginated object with the following top-level parameters.

| Parameter    | Type            | Description                               |
|--------------|-----------------|-------------------------------------------|
| count        | Integer         | Total number of workspaces                |
| next         | URL &#124; null | URL to the next page                      |
| previous     | URL &#124; null | URL to the previous page                  |
| total_pages  | Integer         | Total number of pages                     |
| current_page | Integer         | Current page number                       |
| results      | Array           | Array of workspace report objects (see below) |
| field_types  | String[]        | All standard field types available        |

Each `results` entry contains the following parameters.

| Parameter       | Type     | Description                                                                                                                                                                                                                     |
|-----------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id              | String   | The workspace ID                                                                                                                                                                                                                |
| name            | String   | The workspace name                                                                                                                                                                                                              |
| created_at      | Datetime | When this workspace was created                                                                                                                                                                                                 |
| forms           | Array    | List of form objects in this workspace, each with `id`, `name`, `active` (boolean), and `step_count` (integer)                                                                                               |
| form_field_stats | Object  | Mapping from field type (or `custom_field` for custom fields) to `{ "form_count": int, "field_count": int }`, where `form_count` is distinct forms containing that field type and `field_count` is distinct field instances |

## Workspace Submission Report

```python
import requests

url = "https://api.feathery.io/api/workspace/report/submissions/";
headers = {"Authorization": "Token <API KEY>"}
params = {"billing_cycle_offset": 0, "hidden_field_id": ["account_id", "plan_tier"]}
result = requests.get(url, params=params, headers=headers)
print(result.json())
```

```shell
curl "https://api.feathery.io/api/workspace/report/submissions/?billing_cycle_offset=0&hidden_field_id=account_id&hidden_field_id=plan_tier" \
    -H "Authorization: Token <API KEY>"
```

```javascript
const url = "https://api.feathery.io/api/workspace/report/submissions/?billing_cycle_offset=0&hidden_field_id=account_id&hidden_field_id=plan_tier";
const options = { headers: { Authorization: "Token <API KEY>" } };
fetch(url, options)
    .then((response) => response.json())
    .then(result => console.log(result));
```

> The above command outputs JSON structured like this:

```json
{
  "count": 2,
  "next": null,
  "previous": null,
  "total_pages": 1,
  "current_page": 1,
  "results": [
    {
      "id": "<WORKSPACE ID>",
      "name": "Workspace 1",      
      "created_at": "2020-06-01T00:00:00Z",
      "submissions": 42,
      "hidden_field_counts": {
        "account_id": 38,
        "plan_tier": 30
      }
    }
  ],
  "cycle_start": "2024-01-01",
  "cycle_end": "2024-02-01"
}
```

For each workspace, returns the number of completed submissions within a billing cycle, optionally broken down by hidden field id. This is only available for Feathery's white label product. If querying with the test API key, only test workspaces are returned.

### HTTP Request

`GET https://api.feathery.io/api/workspace/report/submissions/`

### Request Query Parameters

| Parameter             | Type               | Description                                                                                                                                                           |
|-----------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| page                  | Integer (Optional) | Page number. Defaults to 1.                                                                                                                                           |
| page_size             | Integer (Optional) | Results per page. Defaults to 50, max 100.                                                                                                                            |
| billing_cycle_offset  | Integer (Optional) | How many billing cycles back from the current cycle. Defaults to 0 (current cycle). Max 11 for monthly billing cycles, max 1 for yearly billing cycles.               |
| hidden_field_id       | String (Optional)  | Hidden field ID(s) to include per-workspace submission counts for. Can be repeated (`?hidden_field_id=a&hidden_field_id=b`). Max 10 distinct values.                        |

### Response Body

The response is a paginated object with the following top-level parameters.

| Parameter    | Type            | Description                                                    |
|--------------|-----------------|----------------------------------------------------------------|
| count        | Integer         | Total number of workspaces                                     |
| next         | URL &#124; null | URL to the next page                                           |
| previous     | URL &#124; null | URL to the previous page                                       |
| total_pages  | Integer         | Total number of pages                                          |
| current_page | Integer         | Current page number                                            |
| results      | Array           | Array of workspace submission report objects (see below)       |
| cycle_start  | Date            | Start date of the billing cycle (inclusive), e.g. `2024-01-01` |
| cycle_end    | Date            | End date of the billing cycle (exclusive), e.g. `2024-02-01`  |

Each `results` entry contains the following parameters.

| Parameter           | Type    | Description                                                                                                                                           |
|---------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| id                  | String  | The workspace ID                                                                                                                                      |
| name                | String  | The workspace name                                                                                                                                      |
| created_at          | Datetime | When this workspace was created                                                                                                                       |
| submissions         | Integer | Number of distinct completed submissions (Live mode only) in this workspace during the requested billing cycle                                  |
| hidden_field_counts | Object  | Mapping from each requested `hidden_field_id` to the number of submissions that have a non-null value for that ID. Empty object if none requested. |
