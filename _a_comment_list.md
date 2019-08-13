## :tiger: 评论列表

* **功能说明**     
    - 获取评论列表    
    - 如果targetId和commentType为空.  表示获取全部的评论列表    

* **URL：** https://IP:PORT/admin-api/v1/comment/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | nickName     |String|  | 用户昵称|
    | name     |String|  | 用户名|
    | content     |String|  | 评论内容|
    | targetId     |Long|  | 收藏目标ID|
    | commentType     |String|  | 收藏类型<ul><li>ARTICLE_ANNOUNCEMENT 文章-公告</li><li>ARTICLE_NEWS 文章-资讯</li><li>SERVE_ACTIVITY 服务-活动</li><li>SERVE_COURSE 服务-课程</li></ul>|
    | startTime     |Date|  | 开始时间|
    | endTime     |Date|  | 结束时间|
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
                        "nickName":"18010558729",
                        "userNo":"201907252151224062682690",
                        "qr":"http://localhost:8080/file/happyjt/resources/201907/25/f6/f62bd927f9bb4c74966542c04d1fcafc.png",
                        "avatarUrl":"http://localhost:8080/file/happyjt/resource/abc.png",
                        "telephone":"18010558730",
                        "bind":true,
                        "name":"李四",
                        "sex":"MALE",
                        "birthday":"2000-01-01",
                        "community":"成龙路社区",
                        "address":"锦江区成龙路",
                        "email":"123@qq.com",
                        "block":true,
                        "userId":1
                    },
                    "serve":{
                        "serveType":"ACTIVITY",
                        "title":"图书馆使用",
                        "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                        "summary":"金堂图书馆,为广大市民开放. 欢迎市民前往",
                        "detail":"金堂县图书馆作为金堂的文化信息资源中心库，以开放的格局推进公益服务，全馆实行免费开放、免证阅览；",
                        "address":"金茂街288号",
                        "images":"http://localhost:8080/file/happyjt/resources/abcd.png,http://localhost:8080/file/happyjt/resources/2.png,http://localhost:8080/file/happyjt/resources/3.png",
                        "totalNumber":100,
                        "numberPerTimes":1,
                        "usageTimes":1,
                        "serveStartTime":"2019-08-01 09:00:00",
                        "serveEndTime":"2019-08-10 12:00:00",
                        "activityCancelHours":3,
                        "activityBookHours":2,
                        "courseBookStartTime":"2019-07-23 12:00:00",
                        "courseBookEndTime":"2019-09-01 12:00:00",
                        "courseClassTime":"每周周一上午9点到12点",
                        "publishStatus":"HAS_PUBLISH",
                        "banner":true,
                        "favorite":false,
                        "comment":false,
                        "serveId":1
                    },
                    "article":{
                        "articleType":"NEWS",
                        "title":"巩固机构改革成果 开创全面深化改革新局面",
                        "subtitle":"习近平总书记在深化党和国家机构改革总结会议上发表的重要讲话",
                        "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
                        "author":"新华网",
                        "viewCount":0,
                        "likeCount":0,
                        "commentCount":0,
                        "banner":true,
                        "publishTime":"2019-07-28 23:19:21",
                        "like":false,
                        "publishStatus":"HAS_PUBLISH",
                        "sequence":1,
                        "articleId":2
                    },
                    "commentType":"ARTICLE_ANNOUNCEMENT",
                    "score":5,
                    "content":"感觉不错哦",
                    "images":"http://localhost:8080/file/happyjt/resources/-png,http://localhost:8080/file/happyjt/resources/2.png",
                    "commentTime":"2019-07-28 23:35:16",
                    "reply":"欢迎下次光临",
                    "replyTime":"2019-07-28 23:35:23",
                    "commentId":1
                }
            ]
        }
    }


    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Comment](_vo_comment)>|   |评论信息  |
