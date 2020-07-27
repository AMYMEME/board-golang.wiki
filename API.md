# User API

## Get ALL members
```http
GET /members
```

## Get particular member by memberID
```http
GET /member/:id
```

## Delete particular member by memberID
```http
DELETE /member/:id
```

## Update particular member by memberID
```http
PUT /member/:id
```

# Post + Comment API

## Get ALL posts
```http
GET /posts
```

## Get particular post by postID
```http
GET /posts/:id
```

## Add particular post
```http
POST /post
```

## Delete particular post by postID
```http
DELETE /post/:id
```

## Update particular member by memberID
```http
PUT /member/:id
```

## Get ALL comments in particular post by postID
```http
GET /post/:id/comments
```

## Add comment in particular post by postID
```http
POST /post/:id/comment
```

## Delete particular comment by commentID
```http
DELETE /comment/:id
```


## Update particular comment by commentID
```http
PATCH /comment/:id
```
