# UserAPI

## `/members`
## `/members`

# 

r.GET("/members", api.GetAllMembers)
	r.GET("/member/:id", api.GetMember)
	r.DELETE("/member/:id", api.DeleteMember)
	r.PUT("/member/:id", api.UpdateMember)

	r.GET("/posts", api.GetAllPosts)
	r.POST("/post", api.AddPost)
	r.GET("/post/:id", api.GetPost)
	r.GET("/post/:id/comments", api.GetAllCommentsByPostId)
	r.POST("/post/:id/comment", api.AddComment)
	r.DELETE("/post/:id", api.DeletePost)
	r.PUT("/post/:id", api.UpdatePost)

	r.DELETE("/comment/:id", api.DeleteComment)
	r.PATCH("/comment/:id", api.UpdateComment)