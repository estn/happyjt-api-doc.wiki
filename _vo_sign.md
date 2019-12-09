
## Sign数据结构

* **响应示例**

    ```json
    {
        "user":{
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
        },
        "scheduleStartTime":"2019-08-14 15:00:00",
        "scheduleEndTime":"2019-08-14 16:00:00",
        "sign":false,
        "status":"PROGRESS",
        "signId":10
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | user |[User](_vo_user)|   | 用户信息 |
    | scheduleStartTime   |Date|   |排期开始时间  |
    | scheduleEndTime   |Date|   |排期结束时间  |
    | sign   |Boolean|   |是否签到  |
    | status   |String|   | 预订状态<ul><li>PROGRESS 进行中</li><li>CANCEL_USER 用户主动取消</li><li>CANCEL_ADMIN 管理员主动取消</li></ul> |
    | signId   |Long|   |签到ID  |






