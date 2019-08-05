## :tiger:更新配置信息接口

* **功能说明**     
    1.更新配置信息接口

* **URL：** https://IP:PORT/admin-api/v1/config/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数** 

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | configId     |Long| Y |配置ID |
    | value     |String| | 值|
    | title     |String| | 标题|
    | remark     |String| | 备注|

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
 
