## :tiger: 删除小程序功能中心客户

* **功能说明**     
    1. 删除小程序功能中心客户   
    2. customerName和telephone均需要唯一     

* **URL：** https://IP:PORT/admin-api/v1/customer/delete

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | customerId     |Long| Y | 客户ID|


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
