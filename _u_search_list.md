## :whale: 用户搜索

* **功能说明**     
    - 用户搜索   
    - 搜索结果包括 新闻、服务和招聘    
    - 此接口不返回搜索结果的总数,直接根据当前返回的数据条数是否等于请求的pageSize进行判断是否有下一页

* **URL：** https://IP:PORT/user-api/v1/search/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | keyword     |String| Y | 搜索关键字|
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "targetId":1,
                "sourceType":"SERVE",
                "subSourceType":"ACTIVITY",
                "title":"图书馆使用",
                "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png"
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | targetId   |Long|   | 目标ID |
    | sourceType   |String|   | 搜索结果类型<ul><li>ARTICLE 文章</li><li>SERVE 服务</li><li>JOB 招聘</li></ul> |
    | subSourceType   |String|   | 子类型<ul><li>ACTIVITY 活动</li><li>COURSE 课程</li><li>ANNOUNCEMENT 公告</li><li>NEWS 新闻</li></ul> |
    | title   |String|   | 标题 |
    | thumbnail   |String|   | 缩略图 |
