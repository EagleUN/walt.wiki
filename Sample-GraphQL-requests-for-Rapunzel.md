# Notifications of a user

```
query {
  NotificationByUser(user: "4372071e-2472-47cb-92dd-f2d9499a8744") {
    notificated_user
    follower
    date
    type
    post_id
  }
}
```

## Response

```
{
  "data": {
    "NotificationByUser": [
      {
        "notificated_user": "4372071e-2472-47cb-92dd-f2d9499a8744",
        "follower": "Christian",
        "date": "2019-06-04 06:39:24.862063",
        "type": "follow",
        "post_id": null
      },
      {
        "notificated_user": "4372071e-2472-47cb-92dd-f2d9499a8744",
        "follower": "Rafael",
        "date": "2019-06-04 10:01:29.801417",
        "type": "share",
        "post_id": "15356b5b-50d0-4e47-b76d-96a840fb4a06"
      },
      {
        "notificated_user": "4372071e-2472-47cb-92dd-f2d9499a8744",
        "follower": "Rafael",
        "date": "2019-06-04 10:20:06.418187",
        "type": "share",
        "post_id": "5d08469d-3851-44c0-b7da-ac366856f600"
      },
      {
        "notificated_user": "4372071e-2472-47cb-92dd-f2d9499a8744",
        "follower": "Rafael",
        "date": "2019-06-04 10:20:10.961241",
        "type": "share",
        "post_id": "18e46c2c-c48a-4f49-80a8-65233419e36e"
      }
    ]
  }
}
```