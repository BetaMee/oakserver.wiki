## REST API

### 1.Article API

获取所有文章：

`GET /rest/article?limit={}&offset={}&sort={}`

通过文章ID获取：

`GET /rest/article/:articleId`

某归档类下有多少文章：

`GET /rest/article/archive/:archiveId?limit={}&offset={}&sort={}`

某作者下有多少文章：

`GET /rest/article/author/:authorId/?limit={}&offset={}&sort={}`


某归档类下某作者有多少文章：

`GET /rest/article/archive/:archiveId/author/:authorId?limit={}&offset={}&sort={}`

生成一篇新文章 createArticle:

`POST /rest/article/create`

```js
<!-- request -->
{
   title: String
   content: String
   author: String // authorId required
   archive: String // archiveId required
}
```

```js
<!-- response -->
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


**PUT /（提供完整资源）**

- 更新一篇文章：`/rest/article/update/:articleId`

**PATCH /（提供部分资源）**

- 发表一篇文章：`/rest/article/publish/:articleId`

- 撤销一篇文章：`/rest/article/unpublish/:articleId`

**DELETE /**

- 删除一篇文章：`/rest/article/delete/:articleId`



### 2.作者

**GET /**

- 获取所有作者：`/rest/author`

- 获取某一个作者: `/rest/author/:authorId`

**POST /**

- 添加一个作者：`/rest/author/create`

**PUT /**

- 更新一个作者：`/rest/author/update/:authorId`

**DELETE /**

- 删除一个作者：`/rest/author/delete/:authorId`


### 3.头像

**POST /**
- 生成某个作者的头像：`/rest/avatar/create/:authorId`

**PUT /**

- 更新某个作者的头像：`/rest/avatar/update/:authorId`

### 4.归档

**GET /**

- 获取所有归档类：`/rest/archive`

- 获取某一个归档：`/rest/archive/:archiveId`

**POST /**

- 创建一个归档信息：`/rest/archive/create`

**PUT /**

- 更新一个归档信息：`/rest/archive/update/:archiveId`

**DELETE /**

- 删除一个归档信息：`/rest/archive/delete/:archiveId`


### 5.登录

- 注册：`/rest/register`

- 登录：`/rest/login`

- 登出：`/rest/logout`