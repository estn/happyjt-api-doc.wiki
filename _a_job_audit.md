## :tiger: 审核招聘

* **功能说明**     
    1. 审核招聘    

* **URL：** https://IP:PORT/admin-api/v1/job/aduit

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | jobId     |Long| Y | 招聘ID|
    | auditStatus     |String| Y |审核状态[NONE_AUDIT-未审核、HAS_AUDIT-已审核] |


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
