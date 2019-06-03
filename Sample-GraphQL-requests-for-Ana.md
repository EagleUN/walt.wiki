# Create follow

## Request

```
mutation {
  createFollow(followerId:"dfcb2566-1a8d-4cb3-9f46-773adee5bfb4", followingId:"35f3e5b9-be19-4533-95ae-5d1f02302de6") {
    followerId
    followingId
  }
}
```

## Response

```
{
  "data": {
    "createFollow": {
      "followerId": "dfcb2566-1a8d-4cb3-9f46-773adee5bfb4",
      "followingId": "35f3e5b9-be19-4533-95ae-5d1f02302de6"
    }
  }
}
```
# Query followers

## Request

```
query {
  followers(userId:"35f3e5b9-be19-4533-95ae-5d1f02302de6"){
    count
    userIds
  }
}
```

## Response
```
{
  "data": {
    "followers": {
      "count": 1,
      "userIds": [
        "dfcb2566-1a8d-4cb3-9f46-773adee5bfb4"
      ]
    }
  }
}
```

# Query following

## Request


```

query {
  following(userId: "dfcb2566-1a8d-4cb3-9f46-773adee5bfb4") {
    count
    userIds
  }
}
```

## Response

```
{
  "data": {
    "following": {
      "count": 1,
      "userIds": [
        "35f3e5b9-be19-4533-95ae-5d1f02302de6"
      ]
    }
  }
}
```

# Query follow

## Request


```
query {
  follows(followerId: "dfcb2566-1a8d-4cb3-9f46-773adee5bfb4", followingId: "35f3e5b9-be19-4533-95ae-5d1f02302de6") {
    follows
  }
}
```

## Response


```

{
  "data": {
    "follows": {
      "follows": true
    }
  }
}
```

# Delete follow

## Request


```
mutation {
  deleteFollow(followerId:"dfcb2566-1a8d-4cb3-9f46-773adee5bfb4", followingId:"35f3e5b9-be19-4533-95ae-5d1f02302de6") {
                followerId
    followingId
  }
}
```

## Response

```
{
  "data": {
    "deleteFollow": {
      "followerId": "dfcb2566-1a8d-4cb3-9f46-773adee5bfb4",
      "followingId": "35f3e5b9-be19-4533-95ae-5d1f02302de6"
    }
  }
}

```
