## :tiger: 管理员列表

* **功能说明**     
    - 后台管理员列表  

* **URL：** https://IP:PORT/admin-api/v1/admin/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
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
                    "adminName":"18010558730",
                    "name":"张三",
                    "telephone":"18010558729",
                    "adminRole":"ADMIN",
                    "permission":"user,comment",
                    "adminId":2
                },
                {
                    "adminName":"18010558730",
                    "name":"张三2",
                    "telephone":"18010558729",
                    "adminRole":"ADMIN",
                    "permission":"user,comment",
                    "adminId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Admin](_vo_admin)>|   | 管理员信息 |
