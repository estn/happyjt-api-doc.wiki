## :whale: 服务排期列表

* **功能说明**     
    1. 服务排期列表  
    2. 只返回**7天**以内的排期. 其中包括当天

* **URL：** https://IP:PORT/user-api/v1/serve/schedule

* **Authorization：** N 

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
                "date":"08-05",
                "week":"周一",
                "scheduleDetails":[
                    {
                        "scheduleDetailId":17,
                        "totalNumber":100,
                        "bookingNumber":0,
                        "time":"上午10至12点"
                    },
                    {
                        "scheduleDetailId":21,
                        "totalNumber":100,
                        "bookingNumber":0,
                        "time":"下午14至16点"
                    }
                ]
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | date   |String|   | 日期.用于显示 |
    | week   |String|   | 周几 |
    | scheduleDetails   |[]|   | 排期详情 |
    | &nbsp;&nbsp;&nbsp;&nbsp;scheduleDetailId   |Long|   | 排期详情ID |
    | &nbsp;&nbsp;&nbsp;&nbsp;totalNumber   |Integer|   | 总人数 |
    | &nbsp;&nbsp;&nbsp;&nbsp;bookingNumber  |Integer|   | 预约人数 |
    | &nbsp;&nbsp;&nbsp;&nbsp;time  |String|   | 时间详情 |
