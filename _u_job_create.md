## :whale: 创建招聘信息

* **功能说明**     
    - 用户新增招聘信息     
    - 招聘信息需要审核后才能显示在客户端   

* **URL：** https://IP:PORT/user-api/v1/job/create

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | title     |String| Y | 招聘标题|
    | thumbnail     |String| Y | 缩略图|
    | salary     |String| Y | 薪资待遇|
    | email     |String| Y | 邮箱|
    | companyName     |String| Y | 公司名称|
    | companyAddress     |String| Y | 公司地址|
    | needNumber     |Integer| Y | 招聘人数|
    | workAddress     |String| Y | 工作地址|
    | description     |String| Y | 岗位详情|
    | workContent     |String| Y | 工作内容|
    | startTime     |Date|  | 开始时间|
    | endTime     |Date|  | 结束时间|
    | welfare     |String| Y | 福利待遇|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "title":"食品仓库管理人员1",
            "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
            "salary":"3000-5000/月",
            "email":"1234@qq.com",
            "companyName":"食品加工有限公司",
            "companyAddress":"成都市金堂县",
            "needNumber":10,
            "workAddress":"成都市金堂县",
            "description":"负责公司食品的仓库库存管理",
            "workContent":"做好数据记录和分析",
            "welfare":"每周双休",
            "payStatus":"HAS_PAY",
            "auditStatus":"NONE_AUDIT",
            "startTime":"2019-08-12 12:00:00",
            "endTime":"2019-10-12 12:00:00",
            "expireTime":"2019-10-12 12:00:00",
            "jobId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Job](_vo_job)|   | 招聘详情 |
