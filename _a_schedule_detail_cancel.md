## :tiger: 管理员取消排期详情

* **功能说明**     
    - 管理员取消某次的排期详情    
    - 取消某次的排期详情会把改期报名的用户全部取消      

* **URL：** https://IP:PORT/admin-api/v1/schedule/detail/cancel

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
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
