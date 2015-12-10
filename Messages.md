## GET `/users/:username/messages/count`

*(IN DEVELOPMENT)*

Returns the number of unread messages for a user. To be released.

#### Request URL
`https://api.scratch.mit.edu/users/:username/messages/count`

#### Request Parameters
* **:username** – the username of the user for whom to get information

#### Example Request
```bash
curl -X GET "https://api.scratch.mit.edu/users/mres/messages/count"
```

#### Example Response
```json
{
    "count": 0
}
```


 