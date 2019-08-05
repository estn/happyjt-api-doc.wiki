## :whale: 评论文章

* **功能说明**     
    1. 评论文章  

* **URL：** https://IP:PORT/user-api/v1/article/comment

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | articleId     |Long| Y | 文章ID|
    | userId     |Long| Y | 用户ID|
    | score     |Double| Y | 评分|
    | content     |String| Y | 评论内容|
    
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
