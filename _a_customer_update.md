## :tiger: 更新小程序功能中心客户

* **功能说明**     
    1. 更新小程序功能中心客户   
    2. customerName和telephone均需要唯一     

* **URL：** https://IP:PORT/admin-api/v1/customer/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | customerId     |Long| Y | 客户ID|
    | providerId     |Long|  | 功能中心ID|
    | customerName     |String|  | 客户名|
    | password     |String|  | 密码|
    | name     |String|  | 姓名|
    | telephone     |String|  | 手机号|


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
            "customerName":"18010558729",
            "name":"李四",
            "telephone":"18010558729",
            "customerId":2
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Customer](_vo_customer)|   | 客户信息 |
