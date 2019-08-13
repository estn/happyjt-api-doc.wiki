## :tiger: 服务列表

* **功能说明**     
    - 服务列表  

* **URL：** https://IP:PORT/admin-api/v1/serve/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | title     |String|  | 服务标题|
    | providerName     |String|  | 功能中心名称|
    | serveType     |String|  | 服务类型 <ul><li>ACTIVITY 服务</li><li>COURSE 课程</li></ul>|
    | publishStatus     |String|  | 发布状态<ul><li>NONE_PUBLISH 未发布</li><li>HAS_PUBLISH 已发布</li></ul>|
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "pageIndex":1,
            "pageSize":1,
            "pageCount":1,
            "totalCount":1,
            "domains":[
                {
                    "provider":{
                        "name":"金堂图书馆",
                        "thumbnail":"http://localhost:8080/file/happyjt/resources/abcdefg.png",
                        "summary":"壹悦书吧,欢迎免费阅读",
                        "address":"金茂街288号",
                        "telephone":"18010558729",
                        "hours":"工作日: 08:00-20:00",
                        "detail":"提供各种少儿阅读书籍",
                        "lng":"104.152279",
                        "lat":"30.61209",
                        "viewCount":2,
                        "score":5,
                        "sequence":1,
                        "providerId":1
                    },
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
                    "activityCancelHours":3,
                    "courseBookStartTime":"2019-07-23 12:00:00",
                    "courseBookEndTime":"2019-09-01 12:00:00",
                    "serveStartTime":"2019-07-23 12:00:00",
                    "serveEndTime":"2019-09-01 12:00:00",
                    "courseClassTime":"每周周一上午9点到12点",
                    "publishStatus":"HAS_PUBLISH",
                    "banner":true,
                    "favorite":false,
                    "comment":false,
                    "serveId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Serve](_vo_serve)>|   | 服务 |
