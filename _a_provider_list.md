## :tiger: 功能中心列表

* **功能说明**     
    - 功能中心列表  

* **URL：** https://IP:PORT/admin-api/v1/provider/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | name     |String|  | 功能中心名称|
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |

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
                    "name":"金堂图书馆",
                    "thumbnail":"http://localhost:8080/file/happyjt/resources/abcdefg.png",
                    "summary":"壹悦书吧,欢迎免费阅读",
                    "address":"金茂街288号",
                    "telephone":"18010558729",
                    "hours":"工作日: 08:00-20:00",
                    "detail":"提供各种少儿阅读书籍",
                    "lng":"104.152279",
                    "lat":"30.61209",
                    "viewCount":0,
                    "score":5,
                    "sequence":1,
                    "providerId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Provider](_vo_provider)>|   | 功能中心集合 |
