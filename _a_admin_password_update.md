## :tiger: 修改管理员密码

* **功能说明**     
    1. 修改后台管理员密码  

* **URL：** https://IP:PORT/admin-api/v1/admin/password/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | adminId     |Long| Y | 管理员ID|
    | password     |String| Y | 新密码|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":true
    }    
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |Boolean|   |  |
