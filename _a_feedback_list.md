## :tiger:  意见列表

* **功能说明**     
    - 获取评论列表    
    - 如果targetId和commentType为空.  表示获取全部的评论列表    

* **URL：** https://IP:PORT/admin-api/v1/feedback/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | nickName     |String|  | 用户昵称|
    | name     |String|  | 用户名|
    | startTime     |Date|  | 开始时间|
    | endTime     |Date|  | 结束时间|
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "pageIndex":1,
            "pageSize":10,
            "pageCount":1,
            "totalCount":1,
            "domains":[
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
            ]
        }
    }


    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Feedback](_vo_feedback)>|   |意见反馈信息  |
