## :tiger: 签到列表

* **功能说明**     
    - 排期详情签到列表    

* **URL：** https://IP:PORT/customer-api/v1/sign/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | scheduleDetailId     |Long|  | 排期详情ID|
    | pageIndex     |Long|  ||
    | pageSize     |Long|  | |

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "pageIndex":1,
            "pageSize":1,
            "pageCount":3,
            "totalCount":3,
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
                    "scheduleStartTime":"2019-08-14 15:00:00",
                    "scheduleEndTime":"2019-08-14 16:00:00",
                    "sign":false,
                    "status":"PROGRESS",
                    "signId":10
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Sign](_vo_sign)>|   |签到信息  |
