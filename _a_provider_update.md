## :tiger: 更新功能中心信息

* **功能说明**     
    1. 更新功能中心信息  

* **URL：** https://IP:PORT/admin-api/v1/provider/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | providerId     |Long| Y | 功能中心ID|
    | name     |String|  | 功能中心名称|
    | thumbnail     |String| | 功能中心缩略图|
    | summary     |String|  | 功能中心简介|
    | address     |String|  | 功能中心地址|
    | telephone     |String|  | 功能中心联系方式|
    | hours     |String|  | 营业时间|
    | detail     |String|  | 服务内容|
    | lng     |String|  | 功能中心经纬度|
    | lat     |String|  | 功能中心经纬度|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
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
            "commentCount":0,
            "score":5,
            "sequence":1,
            "providerId":2
        }
    }
    
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Merchant](_vo_provider)|   | 功能中心信息 |
