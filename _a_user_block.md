## :tiger: 是否禁用用户

* **功能说明**     
    1. 是否禁用用户   
    2. block为true表示禁用. false表示解除禁用   

* **URL：** https://IP:PORT/admin-api/v1/user/block

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | uerId     |Long| Y |用户ID |
    | block     |Boolean| Y |是否禁用<ul><li>true 禁用</li><li>false 解除禁用</li></ul> |


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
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
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[User](_vo_user)|   | 用户信息 |
