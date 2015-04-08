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