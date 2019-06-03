# Create a new user

## Request

```
mutation {
  createUser(user: {
    name: "Diego",
    last_name: "Niquefa",
    email:"sample@gmail.com",
    password: "supersecreto",
    password_confirmation: "supersecreto"
  }){
    id 
    name
    last_name
    email
  }
}
```

## Response

```
{
  "data": {
    "createUser": {
      "id": "6c14ad91-d6f2-4c19-82a3-261a9466ffdf",
      "name": "Diego",
      "last_name": "Niquefa",
      "email": "sample@gmail.com"
    }
  }
}
```

# Query user by id

## Request

```
query {
  userById(id: { id:"6c14ad91-d6f2-4c19-82a3-261a9466ffdf" } ) {
    name
    last_name
    email
  }
}
```

## Response

```
{
  "data": {
    "userById": {
      "name": "Diego",
      "last_name": "Niquefa",
      "email": "sample@gmail.com"
    }
  }
}
```