## :honeybee: 用户签到

* **功能说明**     
    1. 用户签到    

* **URL：** https://IP:PORT/customer-api/v1/serve/sign

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | customerId     |Long| Y | 客户ID|
    | qr     |String| Y | 用户二维码|
    | scheduleDetailId     |Long| Y | 排期详情ID|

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
