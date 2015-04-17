*IN PROGRESS*

Contract is a git repository which:

- Is downloadable for all who wants to use it.
- Contains one or more `*.con.json` file(s). Contract itself is described in these files.
- All `*.con.json` files have format described below.

## Contract schema

```javascript
  {
    "request": {
      "http_method": string,    // GET, POST, ...
      "path": string            // /users/:id/notes
    },
    "responses": [
      {
        "request": {
          "headers": object,    // { "Content-Type": "application/json" }
          "params": object      // { "id": 22 }
        },
        "response": {
          "body_path": string   // /path_to_file/with/response.json
        }
      }
    ]
  }
```

## Schema description

####`request.http_method`
_string, case insensitive_

Possible values: `"get"`, `"post"`, `"put"`, `"patch"`, `"delete"`, `"options"`.

Example:

```javascript
  {
    "request": {
      "http_method": "delete"
    }
  }
```

<br>
####`request.path`
_string, case sensitive, starts with `/`_

URI pattern. Example values: 
- `/users`
- `/users/:id`
- `/users/:id/posts`
- `/users/:id/posts/:post_id`.

If `path` is `/users/:id/posts/:post_id`, sending request to `/users/2/posts/33` means that `id` parameter equals `2` and `post_id` parameter equals `33`.

Example:

```javascript
  {
    "request": {
      "path": "/users/:id/posts"
    }
  }
```

<br>
####`request.responses`
_list of [Response objects](https://github.com/kv109/contracto_sample-contract/wiki/Contract-format#requestresponses-1)_

List of possible responses. Which response will be returned depends on [request.responses[].request](https://github.com/kv109/contracto_sample-contract/wiki/Contract-format#requestresponsesrequest). Response will be returned only if request meets criteria described in [request.responses[].request](https://github.com/kv109/contracto_sample-contract/wiki/Contract-format#requestresponsesrequest).

<br>
####`request.responses[]`
_object, required keys: [response](https://github.com/kv109/contracto_sample-contract/wiki/Contract-format#requestresponsesresponse), optional keys: [request](https://github.com/kv109/contracto_sample-contract/wiki/Contract-format#requestresponsesrequest)_

Response object.

<br>
####`request.responses[].response`
_object, optional keys: body, body_path_

One of optional keys must be present.

<br>
####`request.responses[].response.body_path`
_string, starts with `/`_

Path to file with response body. Content of this file will be returned as a server response. Path is absolute, so `/users/1.json` means `{dir_with_your_contract_repository}/users/1.json`.

```javascript
{
  "responses": [
    {
      "response": {
        "body_path": "/users/1.json"
      }
    }
  ]
}
```

<br>
####`request.responses[].request`
_object, optional keys: headers, params_

<br>
####`request.responses[].request.headers`
_object_

Object with HTTP request headers. Response will be served only if HTTP request contains each header this object also contains. 

Example:

```javascript
{
  "responses": [
    {
      "request": {
        "headers": {
          "Content-Type": "application/json"
        }
      }
    }
  ]
}
```

<br>
####`request.responses[].request.params`
_object_

Object with request params. Response will be served only if HTTP request contains each param this object also contains. 

Example:

```javascript
{
  "request": {
    "path": "/users"
  },
  "responses": [
    {
      "request": {
        "parameters": {
          "search": "John",
          "page": 2
        }
      }
    }
  ]
}
```

Requests with following URI meet criteria above:
- `/users/John?page=2` 
- `/users/John?page=2&per_page=50`

Requests with following URI __do not__ meet criteria above:
- `/users/John?page=3`
- `/users?search=John&page=2`
- `/posts/John?page=2`