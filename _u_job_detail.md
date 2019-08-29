## :whale: 招聘详情

* **功能说明**     
    - 招聘列表    

* **URL：** https://IP:PORT/user-api/v1/job/detail

* **Authorization：** N

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | jobId     |Long|  | 招聘ID|
    

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "user":{
                "nickName":"Estn_Netherlands",
                "userNo":"201908271443426888222259",
                "qr":"http://localhost:8080/file/happyjt/resources/201908/27/74/745fb9b870404f62876217b298650f4d.png",
                "avatarUrl":"https://wx.qlogo.cn/mmopen/vi_32/Q0j4TwGTfTLUyPmib7dvOhkyQk2LViaYN5Pymlic2baVzj441alYAhwhcvGzDUNbDW2AqmO3kn9aLcLg4fMHGIiczQ/132",
                "telephone":"18010558729",
                "bind":true,
                "block":false,
                "subscribe":true,
                "userId":16
            },
            "title":"食品仓库管理人员",
            "thumbnail":"http://localhost:8080/file/happyjt/resources/1.png",
            "salary":"3000-5000/月",
            "email":"1234@qq.com",
            "companyName":"食品加工有限公司",
            "companyAddress":"成都市金堂县",
            "needNumber":10,
            "workAddress":"成都市金堂县",
            "description":"负责公司食品的仓库库存管理",
            "workContent":"做好数据记录和分析",
            "welfare":"每周双休",
            "payStatus":"NONE_PAY",
            "auditStatus":"HAS_AUDIT",
            "startTime":"2019-08-12 12:00:00",
            "endTime":"2019-10-12 12:00:00",
            "expireTime":"2019-10-12 12:00:00",
            "reason":"",
            "jobId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Job](_vo_job)|   | 招聘信息 |
