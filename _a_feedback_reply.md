## :tiger:  回复意见反馈

* **功能说明**     
    1. 管理员后台回复用户的意见反馈    

* **URL：** https://IP:PORT/admin-api/v1/feedback/reply

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | feedbackId     |Long| Y | 回复ID|
    | reply     |String| Y |回复内容 |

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
            "replyTime":"2019-08-03 10:23:28",
            "feedbackId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Feedback](_vo_feedback)|   |意见反馈信息  |
