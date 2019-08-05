## :honeybee: 回复评论

* **功能说明**     
    1. 回复评论    

* **URL：** https://IP:PORT/customer-api/v1/comment/reply

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | commentId     |Long| Y | 评论ID|
    | reply     |String| Y |评论内容 |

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
    | data   |Boolean|   |  |
