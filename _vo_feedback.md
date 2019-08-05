## Feedback数据结构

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
        "content":"哎哟不错嘛",
        "feedbackTime":"2019-08-03 10:14:23",
        "reply":"感谢你的宝贵意见",
        "replyTime":"2019-08-03 10:19:42",
        "feedbackId":1
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| -----   |------       |
    | user     |[User](_vo_user)|  | 用户信息|
    | content     |String|  | 意见反馈内容|
    | feedbackTime     |Date|  | 反馈时间|
    | reply     |String|  | 回复内容|
    | replyTime     |Date|  | 回复时间|
    | feedbackId     |Long|  | 意见反馈ID|




