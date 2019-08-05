## :tiger: 排期列表

* **功能说明**     
    1. 排期列表    
    2. 返回指定服务的全部排期列表    
    3. startTime和endTime如果不为空, 则查询该范围内的排期. serveId为必须参数

* **URL：** https://IP:PORT/admin-api/v1/schedule/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | serveId     |Long| Y | 功能中心ID|
    | startTime     |Date|  | 开始时间|
    | endTime     |Date|  | 结束时间|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "providerId":1,
                "serveId":1,
                "week":2,
                "scheduleStartTime":"18:00",
                "scheduleEndTime":"19:00",
                "totalNumber":100,
                "bookNumber":0,
                "scheduleId":4
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List<[Schedule](_vo_schedule)>|   | 排期信息 |
