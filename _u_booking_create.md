## :whale: 预订服务

* **功能说明**     
    1. 预定服务  

* **URL：** https://IP:PORT/user-api/v1/booking/create

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y |用户ID |
    | scheduleDetailId     |Long| Y |排期详情ID |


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
