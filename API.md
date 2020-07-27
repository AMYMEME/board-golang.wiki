# User API

## Get ALL members
```http
GET /members
```
Request Body: None

## Get particular member by memberID
```http
GET /member/:id
```
Request Body: None


## Delete particular member by memberID
```http
DELETE /member/:id
```
Request Body: None


## Update particular member by memberID
```http
PUT /member/:id
```
Request Body: 
```
{
    "name" : "새로운 이름",
    "level" : 3
}
```
| field | description | type | 
|-------|-------------|------|
| name  | new name to change for memberID(path variable) | string |
| level  | new level to change for memberID(path variable) | int |


# Post + Comment API

## Get ALL posts
```http
GET /posts
```
Request Body: None


## Get particular post by postID
```http
GET /posts/:id
```
Request Body: None


## Add particular post
```http
POST /post
```

Request Body: 
```
{
    "member_id" : 2,
    "title" : "제목입니당",
    "contents" : "글의 내용",
}
```
| field | description | type | 
|-------|-------------|------|
| member_id | writer's memberID for new post | int |
| title | title of new post | string |
| contents | contents body of new post | string |

The field contents is `LONGTEXT` in DB(MySQL)


## Delete particular post by postID
```http
DELETE /post/:id
```
Request Body: None


## Update particular post by postID
```http
PUT /post/:id
```

Request Body: 
```
{
    "title" : "new title",
    "contents" : "새로운 글의 내용임"
}
```
| field | description | type | 
|-------|-------------|------|
| title | title of post(path variable) to change | string |
| contents | contents body of post(path variable) to change | string |

The field contents is `LONGTEXT` in DB(MySQL)



## Get ALL comments in particular post by postID
```http
GET /post/:id/comments
```

Request Body: None


## Add comment in particular post by postID
```http
POST /post/:id/comment
```

Request Body: 
```
{
    "member_id" : 2,
    "contents" : "댓글 테스트"
}
```
| field | description | type | 
|-------|-------------|------|
| member_id | writer's memberID for new comment | int |
| contents | contents body of new comment | string |

The field contents is `VARCHAR(255)` in DB(MySQL)



## Delete particular comment by commentID
```http
DELETE /comment/:id
```
Request Body: None



## Update particular comment by commentID
```http
PATCH /comment/:id
```
Request Body: 
```
{
    "contents" : "새로운 댓글 내용"
}
```
| field | description | type | 
|-------|-------------|------|
| contents | contents body of comment to change | string |

The field contents is `VARCHAR(255)` in DB(MySQL)

