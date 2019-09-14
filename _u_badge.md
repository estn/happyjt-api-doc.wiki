## :whale: 徽章

* **功能说明**     
    - 首页徽章  

* **URL：** https://IP:PORT/user-api/v1/badge

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "announcement":false,
            "news":true,
            "job":false
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | announcement   |Boolean|   | 公告. true有未读消息 |
    | news   |Boolean|   | 新闻. true有未读消息 |
    | job   |Boolean|   | 招聘. true有未读消息 |
