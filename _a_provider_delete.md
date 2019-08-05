## :tiger: 删除功能中心信息

* **功能说明**     
    1. 删除功能中心信息  

* **URL：** https://IP:PORT/admin-api/v1/provider/delete

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | providerId     |Long| Y | 功能中心ID|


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
