## :whale: 文章列表 

* **功能说明**     
    1. 文章列表  

* **URL：** https://IP:PORT/user-api/v1/article/comment/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | articleId     |Long| Y | 文章ID|
    | pageIndex     |Long| Y | |
    | pageSize     |Long| Y | |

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
                    "user":{
                        "nickName":"18010558729",
                        "avatarUrl":"http://localhost:8080/file/happyjt/resource/abc.png",
                        "telephone":"18010558729",
                        "bind":false,
                        "name":"李四",
                        "sex":"MALE",
                        "birthday":"2000-01-01",
                        "community":"成龙路社区",
                        "address":"锦江区成龙路",
                        "email":"123@qq.com",
                        "userId":1
                    },
                    "score":5,
                    "commentTime":"2019-07-16 17:44:11",
                    "content":"不错嘛",
                    "commentId":2
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Comment](_vo_comment)>|   | 评论集合 |
