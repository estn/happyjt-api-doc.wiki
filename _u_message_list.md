## :whale: 消息列表

* **功能说明**     
    - 获取用户消息列表        

* **URL：** https://IP:PORT/user-api/v1/user/message/list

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
            "totalCount":1,
            "domains":[
                {
                    "userMessageType":"ADMIN_CANCEL_ACTIVITY",
                    "userId":17,
                    "providerId":5,
                    "targetId":33,
                    "sendName":"艾比力科技乐园",
                    "sendTime":"2019-09-19 11:16:47",
                    "content":"很抱歉， 您预约的于2019-09-18 09:28:00的测试因为意外情况已被艾比力科技乐园取消了，如有疑问，请致电提供方17630213295",
                    "userMessageId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[UserMessage](_vo_user_message)>|   |用户消息  |
