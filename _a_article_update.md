## :tiger: 更新文章

* **功能说明**     
    1. 更新文章  
    2. 发布文章也用此接口  

* **URL：** https://IP:PORT/admin-api/v1/article/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | articleId     |Long| Y | 文章ID|
    | articleType     |String|  | 文章类型<ul><li>ANNOUNCEMENT 公告</li><li>NEWS 资讯</li></ul>|
    | title     |String|  | 文章标题|
    | subtitle     |String|  | 副标题|
    | thumbnail     |String|  | 缩略图|
    | author     |String|  | 作者|
    | content     |String|  | 文章内容|
    | banner     |Boolean|  | 是否Banner|
    | sequence     |Double|  | 顺序. 越小越靠前|
    | publishStatus     |String|  | 发布状态<ul><li>NONE_PUBLISH 未发布</li><li>HAS_PUBLISH 已发布</li></ul>|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "articleType":"NEWS",
            "title":"巩固机构改革成果 开创全面深化改革新局面",
            "subtitle":"习近平总书记在深化党和国家机构改革总结会议上发表的重要讲话",
            "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
            "author":"新华网",
            "content":"在社会各界引发强烈反响。广大干部群众一致认为，总书记的重要讲话具有很强的思想性、指导性、针对性。大家纷纷表示，要增强“四个意识”、坚定“四个自信”、做到“两个维护”，推动各项改革落实落细落地，不断开创全面深化改革新局面。",
            "viewCount":0,
            "likeCount":0,
            "commentCount":0,
            "banner":false,
            "publishTime":"2019-07-08 22:19:04",
            "like":false,
            "sequence":1,
            "publishStatus":"HAS_PUBLISH",
            "articleId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Article](_vo_article)|   | 商家信息 |
