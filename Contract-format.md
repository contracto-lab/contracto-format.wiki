# IN PROGRESS

```javascript
  {
    "request": {
      "http_method": string,
      "path": string
    },
    "responses": [
      {
        "request": {
          "headers": Headers object,
          "params": Params object
        },
        "response": {
          "body_path": string
        }
      }
    ]
  }
```

####`request.http_method` 

Possible values: `"get"`, `"post"`, `"put"`, `"patch"`, `"delete"`, `"options"`. Case insensitive.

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

URI pattern. Starts with `/`. Example values: 
- `/users`
- `/users/:id`
- `/users/:id/posts`
- `/users/:id/posts/:post_id`.

Sending request to `/users/2/posts/33` means that `id` parameter equals `2` and `post_id` equals `33`.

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

List of [Response objects](https://github.com/kv109/contracto_sample-contract/wiki/Contract-format#requestresponsesrequestheaders).

<br>
####`request.responses[].request.headers`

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

Requests with following URI __will__ meet parameters criteria above:
- `/users/John?page=2` 
- `/users/John?page=2&per_page=50`

Requests with following URI __won't__ meet parameters criteria above:
- `/users/John?page=3`
- `/users?search=John&page=2`
- `/posts/John?page=2`