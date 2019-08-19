## :tiger: 设置招聘过期时间

* **功能说明**     
    - 设置招聘过期时间    

* **URL：** https://IP:PORT/admin-api/v1/job/expire

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | jobId     |Long| Y | 招聘ID|
    | expireTime     |Date| Y | 过期时间|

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
    | data   |Boolean|   | |
