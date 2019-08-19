## :whale: 更新简历

* **功能说明**     
    - 用户更新简历     
    - 用户新增简历和更新简历在同一个接口实现

* **URL：** https://IP:PORT/user-api/v1/resume/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | name     |String| Y | 姓名 |
    | age     |Integer| Y | 年龄|
    | sex     |String| Y | 性别|
    | education     |String| Y | 教育|
    | telephone     |String| Y | 电话|
    | contact     |String| Y | 联系方式|
    | description     |String| Y | 描述|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "userId":1,
            "name":"张三",
            "age":29,
            "sex":"MALE",
            "education":"本科",
            "telephone":"18010558729",
            "contact":"1234444@qqq.com",
            "description":"xxxxx",
            "resumeId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Resume](_vo_resume)|   | 简历详情 |
