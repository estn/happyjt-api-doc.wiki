## :whale: Banner列表

* **功能说明**     
    - 获取Banner列表    

* **URL：** https://IP:PORT/user-api/v1/banner/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**  无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "targetId":1,
                "sourceType":"SERVE",
                "subSourceType":"SERVE_ACTIVITY",
                "title":"图书馆使用",
                "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                "sequence":1,
                "bannerId":1
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List<[Banner](_vo_banner)>|   |banner信息 |
