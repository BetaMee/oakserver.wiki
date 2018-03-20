## REST API

### Article API

- 获取所有文章：

`GET /rest/article?limit={}&offset={}&sort={}`

<br/>

- 通过文章ID获取：

> *fetchArticleById*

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
        "author": "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f",
        "isPublished": false,
        "articleId": "9876fc80-a189-45b8-b08a-7e34c0e36897",
        "archive": "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f",
        "title": "Hello B",
        "content": "Hello world",
        "updatedAt": "2018-2-18 15:53 星期日"
    }
}
```

<br/>

- 某归档类下有多少文章：

`GET /rest/article/archive/:archiveId?limit={}&offset={}&sort={}`

<br/>

- 某作者下有多少文章：

`GET /rest/article/author/:authorId/?limit={}&offset={}&sort={}`

<br/>

- 某归档类下某作者有多少文章：

`GET /rest/article/archive/:archiveId/author/:authorId?limit={}&offset={}&sort={}`

<br/>


- 生成一篇新文章：

> *createArticle*

`POST /rest/article/create`

```js
// request
{
   title:"Hello Title"
   content: "Hello world，new Content"
   author: "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f" // authorId required
   archive: "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f" // archiveId required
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
<br/>

- 更新一篇文章（提供完整资源）：

> *updateArticleById*

`PUT /rest/article/update/:articleId`

```js
// request
{
    title:"Hello Title"
    content: "Hello world，new Content"
    archive: "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f"  // archiveId required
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
        "author": "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f",
        "isPublished": false,
        "articleId": "9876fc80-a189-45b8-b08a-7e34c0e36897",
        "archive": "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f",
        "title": "Hello B",
        "content": "Hello world，哈哈fsdhkfjdskf",
        "updatedAt": "2018-3-18 18:53 星期日"
    }
}
```
<br/>

- 发表一篇文章（提供部分资源）：

`PATCH /rest/article/publish/:articleId`

<br/>

- 撤销一篇文章（提供部分资源）：

`PATCH /rest/article/unpublish/:articleId`

<br/>

- 删除一篇文章：

> *deleteArticleById*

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

***

### Author API

- 获取所有作者：

`GET /rest/author`

<br/>

- 获取某一个作者: 

> *fetchAuthorById*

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
        "name": "Vickie",
        "avatar": null,
        "authorId": "77fbee39-d3ee-4580-9ba4-fd96de2571db",
        "email": null,
        "updatedAt": "2018-3-10 16:37 星期六"
    }
}
```
<br/>

- 添加一个作者：

> *createAuthor*

`POST /rest/author/create`

```js
// request
{
    name: "Vickie"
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
        "name": "Vickie",
        "gender": "F",
        "email": "example@gmail.com",
        "social": "github",
        "avatar": "someimageurl",
        "createdAt": "2018-3-18 19:5 星期日",
        "updatedAt": "2018-3-18 19:5 星期日"
    }
}
```
<br/>

- 更新一个作者：

> *updateAuthorById*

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
<br/>

- 删除一个作者：

> *deleteAuthorById*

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

- 生成某个作者的头像：

`POST /rest/avatar/create/:authorId`

<br/>

- 更新某个作者的头像：

`PUT /rest/avatar/update/:authorId`

<br/>

***
### Archive API

- 获取所有归档类：

`GET /rest/archive`

<br/>

- 获取某一个归档：

> *fetchArchiveById*

`GET /rest/archive/:archiveId`

```js
// response
{
    "action": "GET",
    "message": "get archive successfully",
    "code": "20011",
    "success": true,
    "item": {
        "name": "Life Logs",
        "archiveId": "9e72abbd-68a4-4537-a794-4eed776c0e",
        "updatedAt": "2018-3-1 23:39 星期四"
    }
}
```

<br/>

- 创建一个归档信息：

> *createArchive*

`POST /rest/archive/create`

```js
// request
{
 name: "Lifelogs"
}
```

```js
// response
{
    "action": "CREATE",
    "message": "archive create successfully",
    "code": "20021",
    "success": true,
    "item": {
        "archiveId": "992345e0-6453-4beb-982c-776dfa9e9dbc",
        "name": "Lifelogs",
        "createdAt": "2018-3-19 0:4 星期一",
        "updatedAt": "2018-3-19 0:4 星期一"
    }
}
```
<br/>

- 更新一个归档信息：

> *updateArchiveById*

`PUT /rest/archive/update/:archiveId`

```js
// request
{
    name: "JS Logs"
}
```

```js
{
    "action": "UPDATE",
    "message": "archive updated successfully",
    "code": "20031",
    "success": true,
    "item": {
        "name": "JS Logs",
        "archiveId": "9e72abbd-68a4-4537-a794-4eed776c0e",
        "updatedAt": "2018-3-19 0:5 星期一"
    }
}
```
<br/>

- 删除一个归档信息：

> *deleteArchiveById*

`DELETE /rest/archive/delete/:archiveId`

```js
// response
{
    "action": "DELETE",
    "message": "archive deleted successfully",
    "code": "20041",
    "success": true
}
```

***

### User API

- 注册：

> *UserRegister*

`POST /rest/user/register`

```js
// request
{
    username: "Vickie"
    password: "123456"
}
```

```js
// response
{
    "message": "user registered successfuly",
    "userInfo": {
        "userId": "b2a07d19-7b63-40c5-bfda-38bd96f6fd74",
        "username": "Vickie",
        "profileId": "b029c16e-8d09-47eb-9c51-1a8ad3169920" // authorId
    },
    "token": "",
    "success": true,
    "code": "10031"
}
```
<br/>

- 登录：

> *UserLogin*

`POST /rest/user/login`

```js
// request
{
    username: "Vickie"
    password: "123456"
}
```

```js
// response
{
    "message": "user login successfully",
    "success": true,
    "code": "10011",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI5ZmM3ZjVjMS04MDVmLTRkZmYtOTRjMy1lYjZiOGE4OWIzNmYiLCJ1c2VybmFtZSI6InZpa2llbiIsImlhdCI6MTUyMTM4OTM0NywiZXhwIjoxNTIxNDc1NzQ3fQ.0mLy-1wZJKRNhVqs8YqFM-ogwJS3I41iWIp-sc3BKCE",
    "userId": "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f",
    "profileId": "77fbee39-d3ee-4580-9ba4-fd96de2571db"
}
```
<br/>

- 登出：

> *UserLogout*

`POST /rest/user/logout`

```js
// request
{
    userId: "9fc7f5c1-805f-4dff-94c3-eb6b8a89b36f"
    username: "Vickie"
}
```

```js
// response
{
    "message": "user logout successfully",
    "success": true,
    "code": "10021"
}
```
<br/>
