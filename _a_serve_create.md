## :tiger: 新增服务

* **功能说明**     
    1. 新增服务  

* **URL：** https://IP:PORT/admin-api/v1/serve/create

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | providerId     |Long| Y | 功能中心ID|
    | serveType     |String| Y | 服务类型 <ul><li>ACTIVITY 服务</li><li>COURSE 课程</li></ul> |
    | title     |String| Y | 服务标题|
    | thumbnail     |String| Y | 缩略图|
    | summary     |String| Y | 简介|
    | detail     |String| Y | 内容|
    | address     |String| Y | 地址|
    | images     |String[]| Y | 图集(多张图集使用","分隔开)|
    | totalNumber     |Integer| Y | 预约人数|
    | numberPerTimes     |Integer| Y | 每次人数|
    | usageTimes     |Integer| Y | 使用次数|
    | serveStartTime     |Date| Y | 服务开始时间|
    | serveEndTime     |Date| Y | 服务结束时间|
    | activityBookHours     |Integer| Y | 活动提前几小时可取消|
    | activityCancelHours     |Integer| Y | 活动提前预订时间|
    | courseBookStartTime     |Date| Y | 课程开始时间|
    | courseBookEndTime     |Date| Y | 课程开始时间|
    | courseClassTime     |String| Y | 课程上课时间描述|
    | banner     |Boolean|  Y| |


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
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
            "serveType":"COURSE",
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
            "activityBookHours":2,
            "courseBookStartTime":"2019-07-23 12:00:00",
            "courseBookEndTime":"2019-09-01 12:00:00",
            "serveStartTime":"2019-07-23 12:00:00",
            "serveEndTime":"2019-09-01 12:00:00",
            "courseClassTime":"每周周一上午9点到12点",
            "publishStatus":"HAS_PUBLISH",
            "banner":true,
            "favorite":false,
            "comment":false,
            "serveId":2
        }
    }


    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Serve](_vo_serve)|   | 服务 |
