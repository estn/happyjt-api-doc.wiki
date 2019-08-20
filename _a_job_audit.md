## :tiger: 审核招聘

* **功能说明**     
    - 审核招聘    
    - 如果审核未通过将进行退款操作

* **URL：** https://IP:PORT/admin-api/v1/job/aduit

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | jobId     |Long| Y | 招聘ID|
    | auditStatus     |String| Y |审核状态<ul><li>NONE_AUDIT 未审核</li><li>HAS_AUDIT 已审核</li><li>FAIL_AUDIT 审核失败</li></ul> |
    | reason     |String| Y | 审核失败原因|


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
