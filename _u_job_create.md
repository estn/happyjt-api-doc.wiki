## :whale: 创建招聘信息

* **功能说明**     
    - 用户新增招聘信息     
    - 招聘信息需要支付并且审核后才能显示在客户端   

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
    | salaryType     |String| Y | 薪资类型<ul><li>YEAR 年薪</li><li>MONTH 月薪</li></ul>|
    | companyName     |String| Y | 公司名称|
    | companyAddress     |String| Y | 公司地址|
    | needNumber     |Integer| Y | 招聘人数|
    | workAddress     |String| Y | 工作地址|
    | description     |String| Y | 岗位详情|
    | workContent     |String| Y | 工作内容|
    | welfare     |String| Y | 福利待遇|

    

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "title":"食品仓库管理人员",
            "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
            "salary":"3000-5000/月",
            "salaryType":"MONTH",
            "companyName":"食品加工有限公司",
            "companyAddress":"成都市金堂县",
            "needNumber":10,
            "workAddress":"成都市金堂县",
            "description":"负责公司食品的仓库库存管理",
            "workContent":"做好数据记录和分析",
            "welfare":"每周双休",
            "payStatus":"NONE_PAY",
            "auditStatus":"NONE_AUDIT",
            "jobId":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Job](_vo_job)|   | 招聘详情 |
