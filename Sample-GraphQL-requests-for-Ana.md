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

# Get list of other users

Returns a list of all users, except itself. Includes information of weather the user user follows and is being followed by each other user.

# Request

```
{
  userList(userId: "d7afe41f-d5d9-4368-9f5f-4830d2c57fab") {
    count
    otherUsers {
      id
      name
      lastName
      iFollow
      followsMe
    }
  }
}
```

# Response
```
{
  "data": {
    "userList": {
      "count": 4,
      "otherUsers": [
        {
          "id": "e975a3e5-fdd6-45db-80df-a8f16fae9fea",
          "name": "Christian",
          "lastName": "Sanabria",
          "iFollow": false,
          "followsMe": false
        },
        {
          "id": "77bd2e0f-50fe-4c58-9800-1db11035ef64",
          "name": "Laura",
          "lastName": "Santos",
          "iFollow": false,
          "followsMe": false
        },
        {
          "id": "6b8cc5c8-72bd-48b2-bbe6-efc536e8f90f",
          "name": "Juan Diego",
          "lastName": "Moreno",
          "iFollow": false,
          "followsMe": false
        },
        {
          "id": "6c14ad91-d6f2-4c19-82a3-261a9466ffdf",
          "name": "Diego",
          "lastName": "Niquefa",
          "iFollow": false,
          "followsMe": false
        }
      ]
    }
  }
}
```