## GET `/proxy/featured`
Returns projects and studios for the following homepage rows:

* Featured projects
* Featured studio
* Recently shared projects
* What the community is loving
* What the community is remixing 

#### Request URL
`https://api.scratch.mit.edu/proxy/featured`
#### Example Request
```bash
curl -X GET "https://api.scratch.mit.edu/proxy/featured"
```

#### Example Response
```json
{
"community_newest_projects":[{"thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/9051/4873.png","title":"Christmas CC - ENTRY","creator":"Auburntea5","type":"project","id":90514873,"love_count":0}],
"community_most_remixed_projects":[{"title":"PlatformerAdventure","type":"project","remixers_count":176,"love_count":2591,"thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/8202/5746.png","creator":"2sad4me","id":82025746}],
"community_featured_studios":[{"thumbnail_url":"//cdn.scratch.mit.edu/static/site/galleries/thumbnails/167/2166.png","type":"gallery","id":1672166,"title":"We Bare Bears Studio"}],
"community_most_loved_projects":[{"thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/8927/3576.png","title":"Kano","creator":"RRReol","type":"project","id":89273576,"love_count":191}],
"community_featured_projects":[{"thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/7879/8044.png","title":"ice basketball","creator":"pgpg","type":"project","id":78798044,"love_count":332}],

}
```

--------------------------------
## GET `/proxy/featured/:id/featured`
Returns projects for the following custom homepage rows. If a custom homepage row is empty then the row is not returned:

* Projects by Scratchers I am following
* Projects loved by Scratchers I am following
* Projects in studios I am following

#### Request Parameters
* **:id** – the key in the auth_table [Please correct if I am wrong] . rattar2 key would be 9404324
  
#### Request URL
`https://api.scratch.mit.edu/proxy/users/9404324/featured`
#### Example Request
```bash
curl -X GET "https://api.scratch.mit.edu/proxy/users/9404324/featured"
```

#### Example Response
```json
{
"custom_projects_by_following":[{"title":"Test","type":"project","remixers_count":"0","love_count":"0","thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/9006/0756.png","creator":"rattar2ping","id":"90060756"}],
"custom_projects_in_studios_following":[{"title":"Graphical Coolness Lady&bug-91","type":"project","remixers_count":"0","love_count":"0","thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/8974/5095.png","creator":"rattar2","id":"89745095"},{"title":"Cloud 94 remix-91","type":"project","remixers_count":"0","love_count":"0","thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/8974/3033.png","creator":"rattar2","id":"89743033"},{"title":"Graphical Coolness Ladybug-102","type":"project","remixers_count":"0","love_count":"0","thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/8974/4877.png","creator":"rattar2","id":"89744877"},{"title":"Graphical Coolness Ladybug3-86","type":"project","remixers_count":"0","love_count":"0","thumbnail_url":"//cdn.scratch.mit.edu/static/site/projects/thumbnails/8974/5310.png","creator":"rattar2","id":"89745310"}]
}
```
--------------------------------
## GET `/proxy/users/:id/activity`
Returns the current social activity for the the users that user<:id> is following. i.e What's Happening Box homepage

#### Request Parameters
* **:id** – The username

#### Request URL
`https://api.scratch.mit.edu/proxy/users/rattar2/activity`
`https://api.scratch.mit.edu/proxy/users/rattar2/activity?limit=5`
#### Example Request
```bash
curl -X GET "https://api.scratch.mit.edu/proxy/users/rattar2/activity"
```

#### Example Response
```json
[
{"obj_id":89754173,"datetime_created":"2015-12-07T20:29:59",
"actor":
{"username":"rattar2ping","pk":13860767,"thumbnail_url":"//cdn.scratch.mit.edu/static/site/users/avatars/default.png","admin":false},"pk":201240998,"message":"\nfavorited\n   <a href=\"/projects/89754173/\">LDYBU2_1448996730</a>","extra_data":{"project_title":"LDYBU2_1448996730"},"type":3},{"obj_id":89754173,"datetime_created":"2015-12-07T20:29:59","actor":
{"username":"rattar2ping","pk":13860767,"thumbnail_url":"//cdn.scratch.mit.edu/static/site/users/avatars/default.png","admin":false},"pk":201240994,"message":"\nloved\n    <a href=\"/projects/89754173/\">LDYBU2_1448996730</a>","extra_data":{"project_title":"LDYBU2_1448996730"},"type":2},{"obj_id":90060756,"datetime_created":"2015-12-03T17:51:10","actor":
{"username":"rattar2ping","pk":13860767,"thumbnail_url":"//cdn.scratch.mit.edu/static/site/users/avatars/default.png","admin":false},"pk":200187406,"message":"\nshared the project \n    <a href=\"/projects/90060756/\" data-tag=\"object\">Test</a>","extra_data":{"project_title":"Test"},"type":10}
]

```
--------------------------------
## GET `/proxy/users/:id/activity/count`
Returns the number of unread messages. [Please correct if I am wrong]

#### Request Parameters
* **:id** – The username

#### Request URL
`https://api.scratch.mit.edu/proxy/users/rattar2/activity/count`

#### Example Request
```bash
curl -X GET "https://api.scratch.mit.edu/proxy/users/rattar2/activity/count"
```

#### Example Response
```json
{"msg_count":0}


```