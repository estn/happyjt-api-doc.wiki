
## Job数据结构

* **响应示例**

    ```json
    {
        "user":{
            "nickName":"柳波",
            "avatarUrl":"http://localhost:8080/file/happyjt/resources/abc.png",
            "telephone":"18010558729",
            "bind":false,
            "name":"左柳波",
            "sex":"MALE",
            "birthday":"1987-02-09",
            "community":"粮丰社区",
            "address":"成都市锦江区",
            "email":"estn.zuo@gmail.com",
            "userId":1
        },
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
        "banner":true,
        "jobId":1
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| -----   |------       |
    | user     |[User](_vo_user)|  | 用户|
    | title     |String|  | 招聘标题|
    | thumbnail     |String|  | 缩略图|
    | salary     |String|  | 薪资待遇|
    | salaryType     |String|  | 薪资类型<ul><li>YEAR 年薪</li><li>MONTH 月薪</li></ul>|
    | companyName     |String|  | 公司名称|
    | companyAddress     |String|  | 公司地址|
    | needNumber     |Integer|  | 招聘人数|
    | workAddress     |String|  | 工作地址|
    | description     |String|  | 岗位详情|
    | workContent     |String|  | 工作内容|
    | welfare     |String|  | 福利待遇|
    | payStatus     |String|  | 支付状态 <ul><li>NONE_PAY 未支付</li><li>HAS_PAY 已支付</li></ul>|
    | auditStatus     |String|  | 审核状态<ul><li>NONE_AUDIT 未审核</li><li>HAS_AUDIT 已审核</li><li>FAIL_AUDIT 审核失败</li></ul>|
    | banner     |Boolean|  | 是否Banner|
    | jobId     |Long|  | 招聘ID|





