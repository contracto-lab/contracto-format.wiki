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

####`request.http_method` 

Possible values: `"get"`, `"post"`, `"put"`, `"patch"`, `"delete"`, `"options"`.

</br>
####`request.path`

URI pattern. Starts with `/`. Examples: 
- `/users`
- `/users/:id`
- `/users/:id/posts`
- `/users/:id/posts/:post_id`.

Sending request to `/users/2/posts/33` means that `id` parameter equals `2` and `post_id` equals `33`.