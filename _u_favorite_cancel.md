## :whale: 取消收藏

* **功能说明**     
    1. 用户取消收藏    

* **URL：** https://IP:PORT/user-api/v1/favorite/cancel

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | targetId     |Long| Y | 收藏目标ID|
    | favoriteType     |String| Y | 收藏类型<ul><li>ARTICLE_ANNOUNCEMENT 文章-公告</li><li>ARTICLE_NEWS 文章-资讯</li><li>SERVE_ACTIVITY 服务-活动</li><li>SERVE_COURSE 服务-课程</li><li>JOB 招聘</li></ul>|
    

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
