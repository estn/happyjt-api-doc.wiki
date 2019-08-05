## :whale: 用户评论

* **功能说明**     
    1. 用户添加评论        
    2. 评论只能针对文章和服务进行    
    3. 对于文章而言.  任何人都可以评论,但是只能评论一次   
    4. 对于活动而言.  需要预约服务了之后才可以评论.同时也只能评论一次

* **URL：** https://IP:PORT/user-api/v1/comment/create

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | targetId     |Long| Y | 收藏目标ID|
    | commentType     |String| Y | 收藏类型<ul><li>ARTICLE_ANNOUNCEMENT 文章-公告</li><li>ARTICLE_NEWS 文章-资讯</li><li>SERVE_ACTIVITY 服务-活动</li><li>SERVE_COURSE 服务-课程</li></ul>|
    | score     |Double| Y | 评论分数|
    | content     |String|  | 评论内容|
    | images     |String| Y | 评论图集.多张图片使用","分隔|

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
