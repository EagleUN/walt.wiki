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

# Query all users

```
query {
  allUsers {
    total 
    list {
      id 
      name 
      last_name 
      email
    }
  }
}
```

# Response

```
{
  "data": {
    "allUsers": {
      "total": 4,
      "list": [
        {
          "id": "e975a3e5-fdd6-45db-80df-a8f16fae9fea",
          "name": "Christian",
          "last_name": "Sanabria",
          "email": "sample3@unal.edu.co"
        },
        {
          "id": "77bd2e0f-50fe-4c58-9800-1db11035ef64",
          "name": "Laura",
          "last_name": "Santos",
          "email": "sample2@unal.edu.co"
        },
        {
          "id": "6b8cc5c8-72bd-48b2-bbe6-efc536e8f90f",
          "name": "Juan Diego",
          "last_name": "Moreno",
          "email": "sample1@unal.edu.co"
        },
        {
          "id": "6c14ad91-d6f2-4c19-82a3-261a9466ffdf",
          "name": "Diego",
          "last_name": "Niquefa",
          "email": "sample@gmail.com"
        }
      ]
    }
  }
}
```


# Create new session

## Request

```
mutation  {
  createNewUserSession(user: { email: "niquefa.rafael@gmail.com", password:"supersecreto"} ) {
    id
    session
  }
}

```

## Response

```
{
  "data": {
    "createNewUserSession": {
      "id": "4372071e-2472-47cb-92dd-f2d9499a8744",
      "session": true
    }
  }
}
```


# Update user

```
mutation {
  updateUser( user:{
    name: "Rafael Alberto"
    last_name: "Niquefa"
    email: "niquefa.rafael@gmail.com"
    password: "supersecreto"
    password_confirmation: "supersecreto"
  	current_password: "supersecreto"
  }) {
    id 
    name 
    last_name
    email
  }
}

```