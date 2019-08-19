## :whale: 用户简历详情

* **功能说明**     
    - 获取用户的简历详情     
    - 如果用户未填写过简历.那么第一次获取所有字段为空

* **URL：** https://IP:PORT/user-api/v1/resume/detail

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "userId":1,
            "name":"张三",
            "age":29,
            "sex":"MALE",
            "education":"本科",
            "telephone":"18010558729",
            "contact":"1234444@qqq.com",
            "description":"xxxxx",
            "resumeId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Resume](_vo_resume)|   | 简历详情 |
