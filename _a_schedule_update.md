## :tiger: 修改排期

* **功能说明**     
    1. 修改排期  

* **URL：** https://IP:PORT/admin-api/v1/schedule/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | scheduleId     |Long| Y | 排期ID|
    | serveId     |Long| Y | 功能中心ID|
    | scheduleStartTime     |String| Y | 排期开始时间. |
    | scheduleEndTime     |String|  Y| 排期结束时间. |
    | week     |Integer|  Y| 星期几. 从1到7. [周一:1, 周二:2,...]|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "providerId":1,
            "serveId":1,
            "week":2,
            "scheduleStartTime":"2019-07-31 10:00:00",
            "scheduleEndTime":"2019-07-31 12:00:00",
            "totalNumber":100,
            "bookNumber":0,
            "scheduleId":4
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Schedule](_vo_schedule)|   | 排期信息 |
