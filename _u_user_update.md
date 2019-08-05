## :whale: 更新用户详情

* **功能说明**     
    1. 更新用户详情    

* **URL：** https://IP:PORT/user-api/v1/user/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | nickName     |String|  | 昵称|
    | avatarUrl     |String|  | 头像|
    | telephone     |String|  | 手机|
    | community     |String|  | 社区|
    | bind     |Boolean|  | 是否绑定手机|
    | name     |String|  | 姓名|
    | sex     |String|  | 性别<ul><li>MALE 男性</li><li>FEMALE 女性</li></ul>|
    | birthday     |String|  | 使用须知|
    | address     |String|  | 地址|
    | email     |String|  | 邮箱|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "nickName":"18010558729",
            "userNo":"201907252151224062682690",
            "qr":"http://localhost:8080/file/happyjt/resources/201907/25/f6/f62bd927f9bb4c74966542c04d1fcafc.png",
            "avatarUrl":"http://localhost:8080/file/happyjt/resource/abc.png",
            "telephone":"18010558729",
            "bind":true,
            "name":"李四",
            "sex":"MALE",
            "birthday":"2000-01-01",
            "community":"成龙路社区",
            "address":"锦江区成龙路",
            "email":"123@qq.com",
            "block":false,
            "userId":2
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[User](_vo_user)|   |用户信息 |
