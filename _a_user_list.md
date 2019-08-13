## :tiger: 用户列表

* **功能说明**     
    - 用户列表  

* **URL：** https://IP:PORT/admin-api/v1/user/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | nickName     |String|  | 用户昵称|
    | name     |String|  | 用户名|
    | bind     |Boolean|  | 是否绑定手机|
    | block     |Boolean|  | 是否黑名单|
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
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[User](_vo_user)>|   | 用户信息 |
