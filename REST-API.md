## REST API

### Article API

获取所有文章：

`GET /rest/article?limit={}&offset={}&sort={}`

通过文章ID获取：

**fetchArticleById**

`GET /rest/article/:articleId`

```js
// response
{
    "action": "GET",
    "message": "get article successfully",
    "code": "30011",
    "success": true,
    "item": {
        "createdAt": "2018-2-18 15:43 星期日",
        "author": "someid",
        "isPublished": false,
        "articleId": "9876fc80-a189-45b8-b08a-7e34c0e36897",
        "archive": "someid127",
        "title": "Hello B",
        "content": "Hello world",
        "updatedAt": "2018-2-18 15:53 星期日"
    }
}
```

某归档类下有多少文章：

`GET /rest/article/archive/:archiveId?limit={}&offset={}&sort={}`

某作者下有多少文章：

`GET /rest/article/author/:authorId/?limit={}&offset={}&sort={}`

某归档类下某作者有多少文章：

`GET /rest/article/archive/:archiveId/author/:authorId?limit={}&offset={}&sort={}`

生成一篇新文章：

**createArticle**

`POST /rest/article/create`

```js
// request
{
   title:"Hello Title"
   content: "Hello world，new Content"
   author: "someid" // authorId required
   archive: "someid" // archiveId required
}
```

```js
// response
{
    "action": "CREATE",
    "message": "article created successfully",
    "code": "30041",
    "success": true,
    "item": {
        "articleId": "e19c0375-61ad-4323-bae9-8273fa3b0f68",
        "title": "Fuck Title",
        "content": "Fuck world",
        "author": "authorId",
        "archive": "archiveId",
        "isPublished": false,
        "createdAt": "2018-3-18 12:16 星期日",
        "updatedAt": "2018-3-18 12:16 星期日"
    }
}
```

更新一篇文章（提供完整资源）：

**updateArticleById**

`PUT /rest/article/update/:articleId`

```js
// request
{
    title:"Hello Title"
    content: "Hello world，new Content"
    archive: "someid"  // archiveId required
}
```

```js
// response
{
    "action": "UPDATE",
    "message": "article updated successfully",
    "code": "30051",
    "success": true,
    "item": {
        "createdAt": "2018-2-18 15:43 星期日",
        "author": "someid1111",
        "isPublished": false,
        "articleId": "9876fc80-a189-45b8-b08a-7e34c0e36897",
        "archive": "someid127",
        "title": "Hello B",
        "content": "Hello world，哈哈fsdhkfjdskf",
        "updatedAt": "2018-3-18 18:53 星期日"
    }
}
```

发表一篇文章（提供部分资源）：

`PATCH /rest/article/publish/:articleId`

撤销一篇文章（提供部分资源）：

`PATCH /rest/article/unpublish/:articleId`

删除一篇文章：

**deleteArticleById**

`DELETE /rest/article/delete/:articleId`

```js
// response
{
    "action": "DELETE",
    "message": "article deleted successfully",
    "code": "30061",
    "success": true
}
```


### Author API

获取所有作者：

`GET /rest/author`

获取某一个作者: 

**fetchAuthorById**

`GET /rest/author/:authorId`

```js
// response
{
    "action": "GET",
    "message": "get author successfully",
    "code": "40011",
    "success": true,
    "item": {
        "createdAt": "2018-3-10 16:37 星期六",
        "gender": "F",
        "social": null,
        "name": "vikien",
        "avatar": null,
        "authorId": "77fbee39-d3ee-4580-9ba4-fd96de2571db",
        "email": null,
        "updatedAt": "2018-3-10 16:37 星期六"
    }
}
```

添加一个作者：

**createAuthor**

`POST /rest/author/create`

```js
// request
{
    name: "vikie"
    gender: "F"
    email: "example@gmail.com"
    social: "somesocialurlarray" // not defined
    avatar: "avatar_url"
}
```

```js
// response
{
    "action": "CREATE",
    "message": "author create successfully",
    "code": "40021",
    "success": true,
    "item": {
        "authorId": "ac79c3ad-91b3-4b01-88b0-978863392f3f",
        "name": "vikie",
        "gender": "F",
        "email": "gongxq95@gmail.com",
        "social": "github",
        "avatar": "someimageurl",
        "createdAt": "2018-3-18 19:5 星期日",
        "updatedAt": "2018-3-18 19:5 星期日"
    }
}
```

更新一个作者：

**updateAuthorById**

`PUT /rest/author/update/:authorId`

```js
// request
{
    name: "loveoak"
    gender: "F"
    email: "example@gmail.com"
    social: "somesocialurlarray"
    avatar: "avatar_url"
}
```

```js
// response
{
    "action": "UPDATE",
    "message": "author updated successfully",
    "code": "40031",
    "success": true,
    "item": {
        "createdAt": "2018-3-18 19:9 星期日",
        "gender": "男",
        "social": "somesocialurlarray",
        "name": "loveoak",
        "avatar": "ddddd",
        "authorId": "3f5a150c-d8fd-45e2-a8cd-f0470782b6d4",
        "email": "example@gmail.com",
        "updatedAt": "2018-3-18 19:16 星期日"
    }
}
```

删除一个作者：

**deleteAuthorById**

`DELETE /rest/author/delete/:authorId`

```js
// response
{
    "action": "DELETE",
    "message": "author deleted successfully",
    "code": "40041",
    "success": true
}
```

### Avatar API (TODO)

生成某个作者的头像：

`POST /rest/avatar/create/:authorId`

更新某个作者的头像：

`PUT /rest/avatar/update/:authorId`

### Archive API

获取所有归档类：

`GET /rest/archive`

获取某一个归档：

`GET /rest/archive/:archiveId`

创建一个归档信息：

`POST /rest/archive/create`

更新一个归档信息：

`PUT /rest/archive/update/:archiveId`

删除一个归档信息：

`DELETE /rest/archive/delete/:archiveId`


### User

注册：

`POST /rest/user/register`

登录：

`POST /rest/user/login`

登出：

`POST /rest/user/logout`