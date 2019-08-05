## :tiger: 招聘列表

* **功能说明**     
    1. 获取招聘列表    

* **URL：** https://IP:PORT/admin-api/v1/job/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "pageIndex":1,
            "pageSize":1,
            "pageCount":1,
            "totalCount":1,
            "domains":[
                {
                    "user":{
                        "nickName":"柳波",
                        "avatarUrl":"http://localhost:8080/file/happyjt/resources/abc.png",
                        "telephone":"18010558729",
                        "bind":false,
                        "name":"左柳波",
                        "sex":"MALE",
                        "birthday":"1987-02-09",
                        "community":"粮丰社区",
                        "address":"成都市锦江区",
                        "email":"estn.zuo@gmail.com",
                        "userId":1
                    },
                    "title":"食品仓库管理人员",
                    "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                    "salary":"3000-5000/月",
                    "salaryType":"MONTH",
                    "companyName":"食品加工有限公司",
                    "companyAddress":"成都市金堂县",
                    "needNumber":10,
                    "workAddress":"成都市金堂县",
                    "description":"负责公司食品的仓库库存管理",
                    "workContent":"做好数据记录和分析",
                    "welfare":"每周双休",
                    "payStatus":"NONE_PAY",
                    "auditStatus":"NONE_AUDIT",
                    "banner":true,
                    "jobId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Job](_vo_job)|   |招聘信息 |
