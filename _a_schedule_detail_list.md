## :tiger: 排期详情列表

* **功能说明**     
    - 排期详情列表    
    - 返回指定服务的全部排期详情列表    

* **URL：** https://IP:PORT/admin-api/v1/schedule/detail/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | serveId     |Long| Y | 服务ID|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "scheduleStartTime":"2019-08-07 15:00:00",
                "scheduleEndTime":"2019-08-07 16:00:00",
                "status":"CANCEL_ADMIN",
                "totalNumber":100,
                "bookingNumber":0,
                "signNumber":0,
                "scheduleDetailId":1
            },
            {
                "scheduleStartTime":"2019-08-14 15:00:00",
                "scheduleEndTime":"2019-08-14 16:00:00",
                "status":"PROGRESS",
                "totalNumber":100,
                "bookingNumber":3,
                "signNumber":0,
                "scheduleDetailId":2
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List<[ScheduleDetail](_vo_schedule_detail)>|   | 排期详情信息 |
