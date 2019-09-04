## :honeybee: 服务列表

* **功能说明**     
    - 获取服务列表    

* **URL：** https://IP:PORT/customer-api/v1/serve/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | providerId     |Long| Y | 功能中心ID|
    | type     |Integer| Y | 类型<ul><li>1 今天</li><li>2 最近</li><li>3 历史</li></ul>|
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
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
                "status":"PROGRESS",
                "totalNumber":100,
                "signNumber":1,
                "signs":[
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
                        "scheduleStartTime":"2019-08-07 15:00:00",
                        "scheduleEndTime":"2019-08-07 16:00:00",
                        "sign":false,
                        "status":"PROGRESS",
                        "signId":9
                    }
                ],
                "scheduleDetailId":1
            }
        ]
    }




    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | serve   |[Serve](_vo_serve)|   |服务详情  |
    | scheduleStartTime   |Date|   |排期开始时间  |
    | scheduleEndTime   |Date|   |排期结束时间  |
    | status   |String|   | 预订状态<ul><li>PROGRESS 进行中</li><li>CANCEL_USER 用户主动取消</li><li>CANCEL_ADMIN 管理员主动取消</li></ul> |
    | totalNumber   |Integer|   |总人数  |
    | signNumber   |Integer|   |已签到人数  |
    | scheduleDetailId   |Long|   |排期详情ID  |
    | signs   |List<Sign>|   |签到列表  |
    |   Sign ||   |  |
    |   user |[User](_vo_user)|   | 用户信息 |
    | scheduleStartTime   |Date|   |排期开始时间  |
    | scheduleEndTime   |Date|   |排期结束时间  |
    | sign   |Boolean|   |是否签到  |
    | status   |String|   | 预订状态<ul><li>PROGRESS 进行中</li><li>CANCEL_USER 用户主动取消</li><li>CANCEL_ADMIN 管理员主动取消</li></ul> |
    | signId   |Long|   |签到ID  |

