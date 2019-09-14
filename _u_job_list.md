## :whale: 招聘列表

* **功能说明**     
    - 招聘列表    

* **URL：** https://IP:PORT/user-api/v1/job/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | keyword     |String|  | 搜索关键字|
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
                    "title":"食品仓库管理人员",
                    "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                    "salary":"3000-5000/月",
                    "email":"1234@qq.com",
                    "companyName":"食品加工有限公司",
                    "companyAddress":"成都市金堂县",
                    "needNumber":10,
                    "workAddress":"成都市金堂县",
                    "description":"负责公司食品的仓库库存管理",
                    "workContent":"做好数据记录和分析",
                    "welfare":"每周双休",
                    "payStatus":"HAS_PAY",
                    "auditStatus":"HAS_AUDIT",
                    "startTime":"2019-08-12 12:00:00",
                    "endTime":"2019-10-12 12:00:00",
                    "expireTime":"2019-10-12 12:00:00",
                    "read":false,
                    "jobId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Job](_vo_job)>|   | 招聘信息 |
