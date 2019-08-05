## :tiger: 全部功能中心基础信息

* **功能说明**     
    1. 全部功能中心信息   
    2. 只返回功能中心ID和功能中心名称  

* **URL：** https://IP:PORT/admin-api/v1/provider/all

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**  无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "name":"金堂图书馆",
                "providerId":1
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | name   |String|   | 功能中心名称 |
    | providerId   |Long|   | 功能中心ID |
