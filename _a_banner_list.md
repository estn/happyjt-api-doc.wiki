## :tiger: Banner列表

* **功能说明**     
    1. 获取Banner列表    

* **URL：** https://IP:PORT/admin-api/v1/banner/list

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
                    "targetId":3,
                    "sourceType":"ARTICLE",
                    "title":"巩固机构改革成果 开创全面深化改革新局面",
                    "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                    "sequence":1,
                    "bannerId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domain   |List<[Banner](_vo_banner)>|   |banner信息 |
