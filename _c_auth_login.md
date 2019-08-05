## :honeybee: 客户登录

* **功能说明**     
    1. 客户登录小程序     

* **URL：** https://IP:PORT/customer-api/v1/auth/login

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | customerName     |String| Y | 客户姓名|
    | password     |String| Y | 密码|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "customer":{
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
                "customerName":"18010558729",
                "name":"李四",
                "telephone":"18010558729",
                "customerId":2
            },
            "token":"a1e1f6ac580645c4aa9c6a99d448e366",
            "expireTime":"2019-11-03 11:35:36"
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | customer   |[Customer](_vo_customer)|   | 客户信息 |
    | token   |String|   | token值 |
    | expireTime   |Date|   | token过期时间 |
