
## Customer数据结构

* **响应示例**

    ```json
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
    ```

* **响应参数**

    |   名称   |值类型 | 是否为空 | 描述          |
    | ------  | ------ | ------   | ------        |
    | provider     |[Provider](_vo_provider)|  | 功能中心|
    | customerName        |String  |   | 登录账号   |
    | name        |String  |   |姓名   |
    | telephone        |String  |   | 手机   |
    | customerId        |Long  |   | 客户ID  |
