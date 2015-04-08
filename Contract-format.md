```javascript
  {
    "request": {
      "http_method": "get",
      "path": "/users/:id"
    },
    "responses": [
      {
        "request": {
          "headers": {
            "Content-Type": "application/json"
          },
          "params": {
            "id": 1
          }
        },
        "response": {
          "body_path": "/users/1.json"
        }
      },
      {
        "request": {
          "headers": {
            "Content-Type": "application/json"
          },
          "params": {
            "id": 2
          }
        },
        "response": {
          "body_path": "/users/2.json"
        }
      }
    ]
  }
```

* `request.http_method` 

Possible values: `"get"`, `"post"`, `"put"`, `"patch"`, `"delete"`, `"options"`.

* `request.path`

URI pattern. Starts with `/`. Examples: 
- `/users`
- `/users/:id`
- `/users/:id/posts`
- `/users/:id/posts/:post_id`.

`:id` and `:post_id` will be understood as `id` and `post_id` parameters. Request with following url `/users/2/posts/44` means that `id` parameter will be equal `2`, and `post_id` = `44`.