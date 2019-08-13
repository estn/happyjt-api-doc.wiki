## :tiger: 小程序功能中心客户列表

* **功能说明**     
    - 小程序功能中心客户列表   
    - providerId为空表示获取的全部数据

* **URL：** https://IP:PORT/admin-api/v1/customer/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | customerName     |String|  | 客户名称|
    | name     |String|  | 用户名|
    | providerId     |Long|  | 功能中心ID|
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
                    "customerName":"18010558729",
                    "name":"李四",
                    "telephone":"18010558729",
                    "customerId":2
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Customer](_vo_customer)>|   | 客户信息 |
