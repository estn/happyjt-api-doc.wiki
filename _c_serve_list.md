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
        "data":{
            "pageIndex":1,
            "pageSize":1,
            "pageCount":62,
            "totalCount":62,
            "domains":[
                {
                    "serve":{
                        "serveType":"ACTIVITY",
                        "title":"书本阅读、资料查阅、课题研讨等",
                        "thumbnail":"https://happyjt.cdzzgg.cn/file/resources/201911/26/76/76c4826c75c34288af721b751682ed36.jpg",
                        "summary":"书本阅读、资料查阅、课题研讨等",
                        "detail":"场地免费提供供社区居民书",
                        "address":"金茂街288号",
                        "images":"https://happyjt.cdzzgg.cn/file/resources/201911/26/5d/5d7c15087eab4c5ab1a46badd4d0d92c.jpg",
                        "totalNumber":10000,
                        "numberPerTimes":50,
                        "usageTimes":1,
                        "serveStartTime":"2019-11-26 00:00:00",
                        "serveEndTime":"2020-11-26 23:59:59",
                        "activityCancelHours":12,
                        "activityBookHours":4,
                        "courseBookStartTime":"2019-11-26",
                        "courseBookEndTime":"2019-11-26",
                        "courseClassTime":"",
                        "publishStatus":"HAS_PUBLISH",
                        "publishTime":"2019-11-26 10:01:00",
                        "banner":false,
                        "favorite":false,
                        "comment":false,
                        "serveId":54
                    },
                    "scheduleStartTime":"2019-12-20 09:00:00",
                    "scheduleEndTime":"2019-12-20 20:00:00",
                    "status":"PROGRESS",
                    "totalNumber":10000,
                    "bookingNumber":0,
                    "signNumber":0,
                    "signs":[

                    ],
                    "scheduleDetailId":2123
                }
            ]
        }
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

