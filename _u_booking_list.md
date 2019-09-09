## :whale: 预订列表

* **功能说明**     
    - 用户的预订列表  

* **URL：** https://IP:PORT/user-api/v1/booking/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y |用户ID |
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |


* **响应示例**

    ```json
    {
    "code":"ACK.0001",
    "data":{
        "pageIndex":1,
        "pageSize":10,
        "pageCount":1,
        "totalCount":2,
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
                        "commentCount":1,
                        "score":5,
                        "sequence":1,
                        "providerId":1
                    },
                    "serveType":"COURSE",
                    "title":"上下五千年历史讲解",
                    "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                    "summary":"金堂图书馆,为广大市民开放. 欢迎市民前往",
                    "detail":"上下五千年历史讲解",
                    "address":"金茂街288号",
                    "images":"http://localhost:8080/file/happyjt/resources/abcd.png,http://localhost:8080/file/happyjt/resources/2.png,http://localhost:8080/file/happyjt/resources/3.png",
                    "totalNumber":100,
                    "numberPerTimes":1,
                    "usageTimes":1,
                    "serveStartTime":"2019-08-01 12:00:00",
                    "serveEndTime":"2019-09-01 12:00:00",
                    "activityCancelHours":3,
                    "activityBookHours":2,
                    "courseBookStartTime":"2019-07-23 12:00:00",
                    "courseBookEndTime":"2019-09-01 12:00:00",
                    "courseClassTime":"每周周一上午9点到12点",
                    "publishStatus":"HAS_PUBLISH",
                    "banner":true,
                    "favorite":false,
                    "comment":false,
                    "serveId":2
                },
                "bookingTime":"2019-08-04 21:09:06",
                "week":3,
                "scheduleStartTime":"15:00",
                "scheduleEndTime":"16:00",
                "status":"PROGRESS",
                "serveTime":"周三 15:00-16:00",
                "allowedCancel":true,
                "sign":true,
                "bookingId":3
            }
        ]
    }
}
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | user   |[User](_vo_user)|   | 用户信息 |
    | serve   |[Serve](_vo_serve)|   | 服务详情 |
    | bookingTime   |Date|   | 预订时间 |
    | week   |Integer|   | 周几 |
    | scheduleStartTime   |String|   | 排期开始时间 |
    | scheduleEndTime   |String|   | 排期结束时间 |
    | status   |String|   | 预订状态<ul><li>PROGRESS 进行中</li><li>CANCEL_USER 用户主动取消</li><li>CANCEL_ADMIN 管理员主动取消</li></ul> |
    | bookingId   |Long|   | 预订ID |
    | serveTime   |String|   | 时间 |
    | sign   |Boolean|   | 是否签到<ul><li>true 已签到</li><li>false 未签到</li></ul> 
    | allowedCancel   |Boolean|   | 是否可以取消<ul><li>true 可以取消</li><li>false 不能取消</li></ul> |

