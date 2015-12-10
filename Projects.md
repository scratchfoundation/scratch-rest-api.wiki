### GET `/projects/count/all`

Returns the total number of projects shared on the site.

#### Request URL
`https://api.scratch.mit.edu/projects/count/all`

#### Example Request
```bash
curl -X GET "https://api.scratch.mit.edu/projects/count/all"
```

#### Example Response
```json
{
    "count": 11893951
}
```