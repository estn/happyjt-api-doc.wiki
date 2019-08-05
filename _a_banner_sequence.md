## :tiger: 调整Banner顺序

* **功能说明**     
    1. 调整Banner顺序

* **URL：** https://IP:PORT/admin-api/v1/banner/update/sequence

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | bannerId     |Long| Y |Banner Id |
    | sequence     |Double| Y |顺序 |


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "targetId":1,
            "sourceType":"ARTICLE",
            "title":"巩固机构改革成果 开创全面深化改革新局面",
            "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
            "sequence":2,
            "bannerId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Banner](_vo_banner)|   | |
