## :whale: 收藏列表

* **功能说明**     
    - 用户分类获取收藏列表    
    - 如果favoriteType为空.表示获取全部的收藏内容   

* **URL：** https://IP:PORT/user-api/v1/favorite/list

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | favoriteType     |String|  | 收藏类型<ul><li>ARTICLE_ANNOUNCEMENT 文章-公告</li><li>ARTICLE_NEWS 文章-资讯</li><li>SERVE_ACTIVITY 服务-活动</li><li>SERVE_COURSE 服务-课程</li><li>JOB 招聘</li></ul>|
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
                    "targetId":1,
                    "favoriteType":"SERVE_ACTIVITY",
                    "favoriteTime":"2019-07-28 23:07:49",
                    "title":"图书馆使用",
                    "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                    "summary":"金堂图书馆,为广大市民开放. 欢迎市民前往"
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | targetId   |Long|   | 目标ID |
    | favoriteType   |String|   | 收藏类型<ul><li>ARTICLE_ANNOUNCEMENT 文章-公告</li><li>ARTICLE_NEWS 文章-资讯</li><li>SERVE_ACTIVITY 服务-活动</li><li>SERVE_COURSE 服务-课程</li><li>JOB 招聘</li></ul> |
    | favoriteTime   |Date|   | 收藏时间 |
    | title   |String|   | 标题 |
    | thumbnail   |String|   | 缩略图 |
    | summary   |String|   | 简介 |
