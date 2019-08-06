## :tiger: 管理员详情

* **功能说明**     
    - 管理员详情  

* **URL：** https://IP:PORT/admin-api/v1/admin/detail

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | adminId     |Long| Y | 管理员Id|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "adminName":"18010558730",
            "name":"张三",
            "telephone":"18010558729",
            "adminRole":"ADMIN",
            "permission":"user,comment",
            "adminId":2
        }
    }
    
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Admin](_vo_admin)|   | 管理员信息 |
