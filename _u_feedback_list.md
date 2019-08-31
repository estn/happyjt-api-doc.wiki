## :whale: 意见反馈列表

* **功能说明**     
    - 意见反馈列表       

* **URL：** https://IP:PORT/user-api/v1/feedback/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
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
            "totalCount":2,
            "domains":[
                {
                    "content":"哎哟不错嘛",
                    "feedbackTime":"2019-08-31 11:36:26",
                    "feedbackId":2
                },
                {
                    "content":"哎哟不错嘛",
                    "feedbackTime":"2019-08-03 10:14:23",
                    "reply":"感谢你的宝贵意见",
                    "replyTime":"2019-08-03 10:23:28",
                    "feedbackId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Feedback](_vo_feedback)|   |意见反馈详情  |
