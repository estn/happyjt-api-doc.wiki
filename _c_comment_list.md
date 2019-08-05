## :honeybee: 评论列表

* **功能说明**     
    1. 获取评论列表    

* **URL：** https://IP:PORT/customer-api/v1/comment/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | serveId     |Long| Y | 服务ID|
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "comments":{
                "pageIndex":1,
                "pageSize":10,
                "pageCount":1,
                "totalCount":1,
                "domains":[
                    {
                        "user":{
                            "nickName":"18010558729",
                            "userNo":"201907252151224062682690",
                            "qr":"http://localhost:8080/file/happyjt/resources/201907/25/f6/f62bd927f9bb4c74966542c04d1fcafc.png",
                            "avatarUrl":"http://localhost:8080/file/happyjt/resource/abc.png",
                            "telephone":"18010558730",
                            "bind":true,
                            "name":"李四",
                            "sex":"MALE",
                            "birthday":"2000-01-01",
                            "community":"成龙路社区",
                            "address":"锦江区成龙路",
                            "email":"123@qq.com",
                            "block":false,
                            "userId":1
                        },
                        "serve":{
                            "serveType":"ACTIVITY",
                            "title":"图书馆使用",
                            "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                            "summary":"金堂图书馆,为广大市民开放. 欢迎市民前往",
                            "detail":"金堂县图书馆作为金堂的文化信息资源中心库，以开放的格局推进公益服务，全馆实行免费开放、免证阅览；",
                            "address":"金茂街288号",
                            "images":"http://localhost:8080/file/happyjt/resources/abcd.png,http://localhost:8080/file/happyjt/resources/2.png,http://localhost:8080/file/happyjt/resources/3.png",
                            "totalNumber":100,
                            "numberPerTimes":1,
                            "usageTimes":1,
                            "serveStartTime":"2019-08-01 09:00:00",
                            "serveEndTime":"2019-08-10 12:00:00",
                            "activityCancelHours":3,
                            "activityBookHours":2,
                            "courseBookStartTime":"2019-07-23 12:00:00",
                            "courseBookEndTime":"2019-09-01 12:00:00",
                            "courseClassTime":"每周周一上午9点到12点",
                            "publishStatus":"HAS_PUBLISH",
                            "banner":true,
                            "favorite":false,
                            "comment":false,
                            "serveId":1
                        },
                        "commentType":"SERVE_ACTIVITY",
                        "score":5,
                        "content":"感觉不错哦",
                        "images":"http://localhost:8080/file/happyjt/resources/1.png,http://localhost:8080/file/happyjt/resources/2.png",
                        "commentTime":"2019-08-03 09:44:23",
                        "commentId":2
                    }
                ]
            },
            "replyCount":0
        }
    }




    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | comments   |List<[Comment](_vo_comment)>|   |评论信息  |
    | replyCount   |Integer|   |已回复的评论数  |
