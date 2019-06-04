# Create post

## Request

```
mutation {
  createPost(post: {content: "La luna es redonda", idCreator: "6c14ad91-d6f2-4c19-82a3-261a9466ffdf"}) {
    id
    idCreator
  }
}
```

## Response

```
{
  "data": {
    "createPost": {
      "id": "d160abfe-bae9-45d6-8d72-3c1c25a7fd4e",
      "idCreator": "6c14ad91-d6f2-4c19-82a3-261a9466ffdf"
    }
  }
}
```