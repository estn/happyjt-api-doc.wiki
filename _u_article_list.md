## :whale: 文章列表

* **功能说明**     
    - 分页获取文章列表  

* **URL：** https://IP:PORT/user-api/v1/article/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | articleType     |String| Y | 文章类型<ul><li>ANNOUNCEMENT 公告</li><li>NEWS 资讯</li></ul>|
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "pageIndex":1,
            "pageSize":1,
            "pageCount":2,
            "totalCount":2,
            "domains":[
                {
                    "articleType":"NEWS",
                    "title":"巩固机构改革成果 开创全面深化改革新局面",
                    "subtitle":"习近平总书记在深化党和国家机构改革总结会议上发表的重要讲话",
                    "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                    "author":"新华网",
                    "viewCount":3,
                    "likeCount":1,
                    "commentCount":0,
                    "banner":true,
                    "publishTime":"2019-07-28 23:19:21",
                    "like":false,
                    "publishStatus":"HAS_PUBLISH",
                    "sequence":1,
                    "read":true,
                    "articleId":2
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domain   |List<[Article](_vo_article)>|   | 文章信息集合 |
