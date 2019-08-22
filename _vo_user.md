
## User数据结构

* **响应示例**

    ```json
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
        "subscribe":false,
        "userId":1
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| -----   |------       |
    | nickName     |String|  | 昵称|
    | userNo     |String|  | 用户编号|
    | qr     |String|  | 二维码|
    | avatarUrl     |String|  | 头像|
    | telephone     |String|  | 手机|
    | bind     |Boolean|  | 是否绑定手机|
    | name     |String|  | 姓名|
    | sex     |String|  | 性别<ul><li>MALE 男性</li><li>FEMALE 女性</li></ul>|
    | birthday     |String|  | 生日|
    | community     |String|  | 社区|
    | address     |String|  | 地址|
    | email     |String|  | 邮箱|
    | block     |Boolean|  | 是否禁用|
    | subscribe     |Boolean|  | 是否订阅公众号|
    | userId     |Long|  | 用户ID|




