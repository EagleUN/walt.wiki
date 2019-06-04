# Get home feed for user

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


# Get profile feed for user

## Request

```
query {
  getProfileFeedForUser(id: "4372071e-2472-47cb-92dd-f2d9499a8744") {
    id
    idCreator 
    createdAt
    content
  }
}
```