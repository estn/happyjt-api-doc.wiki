## :whale: 签到列表

* **功能说明**     
    - 用户的签到列表  

* **URL：** https://IP:PORT/user-api/v1/sign/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y |用户ID |
    | serveId     |Long| N |服务ID |
    | bookingId     |Long| N |预订ID |
    | startTime     |Date|  | 开始时间|
    | endTime     |Date|  | 结束时间|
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
                    "scheduleStartTime":"2019-08-07 15:00:00",
                    "scheduleEndTime":"2019-08-07 16:00:00",
                    "sign":true,
                    "signTime":"2019-08-04 21:31:05",
                    "status":"PROGRESS"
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
    | scheduleStartTime   |String|   | 排期开始时间 |
    | scheduleEndTime   |String|   | 排期结束时间 |
    | sign   |Boolean|   | 是否签到 |
    | signTime   |Date|   | 签到时间 |
    | status   |String|   | 状态<ul><li>PROGRESS 进行中</li><li>CANCEL_USER 用户主动取消</li><li>CANCEL_ADMIN 管理员主动取消</li></ul> |

