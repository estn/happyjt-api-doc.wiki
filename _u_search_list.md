## :whale: 用户搜索

* **功能说明**     
    1. 用户搜索   
    2. 搜索结果包括 新闻、服务和招聘    
    3. 此接口不返回搜索结果的总数,直接根据当前返回的数据条数是否等于请求的pageSize进行判断是否有下一页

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
                "sourceType":"ARTICLE",
                "title":"巩固机构改革成果",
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
    | title   |String|   | 标题 |
    | thumbnail   |String|   | 缩略图 |
