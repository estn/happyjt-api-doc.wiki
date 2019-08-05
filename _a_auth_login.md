## :tiger: 管理后台登录

* **功能说明**     
    1. 管理员登录管理系统.   

* **URL：** https://IP:PORT/admin-api/v1/auth/login

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | adminName     |String| Y | 用户名|
    | password     |String| Y | 密码|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "admin":{
                "adminName":"18010558729",
                "name":"张三",
                "telephone":"18010558729",
                "adminRole":"ADMIN",
                "adminId":1
            },
            "token":"debe2438ba4e440eb12e7f33c4ff5f4d",
            "expireTime":"2019-10-07 21:46:23"
        }
    }
    
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | admin   |[Admin](_vo_admin)|   | 管理员信息 |
    | token   |String|   | token值 |
    | expireTime   |Date|   | token过期时间 |
