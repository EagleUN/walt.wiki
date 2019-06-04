# Get home feed for user

## Request

```
query {
  homeFeedForUser(id: "4372071e-2472-47cb-92dd-f2d9499a8744") {
    id
    idCreator 
    createdAt
    content
  }
}
```

## Response

```
{
  "data": {
    "homeFeedForUser": [
      {
        "id": "15356b5b-50d0-4e47-b76d-96a840fb4a06",
        "idCreator": "Rafael Niquefa",
        "createdAt": "2019-06-04T05:02:38.029Z",
        "content": "Me llamo Rafael Niquefa"
      },
      {
        "id": "d160abfe-bae9-45d6-8d72-3c1c25a7fd4e",
        "idCreator": "Diego Niquefa",
        "createdAt": "2019-06-04T04:58:12.485Z",
        "content": "La luna es redonda"
      }
    ]
  }
}
```

# Get profile feed for user

## Request

```
query {
  profileFeedForUser(id: "4372071e-2472-47cb-92dd-f2d9499a8744") {
    id
    idCreator 
    createdAt
    content
  }
}
```

## Response


```
{
  "data": {
    "profileFeedForUser": [
      {
        "id": "15356b5b-50d0-4e47-b76d-96a840fb4a06",
        "idCreator": "Rafael Niquefa",
        "createdAt": "2019-06-04T05:02:38.029Z",
        "content": "Me llamo Rafael Niquefa"
      }
    ]
  }
}
```