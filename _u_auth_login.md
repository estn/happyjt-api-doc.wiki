## :whale:客户小程序登录

* **功能说明**     
    - 客户使用微信登录小程序   
    - 登录前需要拥有授权权限,获取jscode等信息    
    - 如果用户是第一次登录的话,会为其注册一个账号. 如果是非第一次登录就会直接更新基本信息

* **URL：** https://IP:PORT/user-api/v1/auth/login

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | code     |String| Y | jscode|
    | nickName     |String| Y | 昵称|
    | avatarUrl     |String| Y | 头像|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "user":{
                "nickName":"18010558729",
                "userNo":"201907252151224062682690",
                "qr":"http://localhost:8080/file/happyjt/resources/201907/25/f6/f62bd927f9bb4c74966542c04d1fcafc.png",
                "avatarUrl":"http://localhost:8080/file/happyjt/resource/abc.png",
                "telephone":"18010558729",
                "bind":true,
                "subscribe":false,
                "name":"李四",
                "sex":"MALE",
                "birthday":"2000-01-01",
                "community":"成龙路社区",
                "address":"锦江区成龙路",
                "email":"123@qq.com",
                "userId":2
            },
            "token":"f6248bf78b594f049df7ce67b493d765",
            "expireTime":"2019-10-25 21:54:24"
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | user   |[User](_vo_user)|   | 用户信息 |
    | token   |String|   | token值 |
    | expireTime   |Date|   | token过期时间 |
