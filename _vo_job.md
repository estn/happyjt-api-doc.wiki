
## Job数据结构

* **响应示例**

    ```json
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
            "block":false,
            "userId":1
        },
        "title":"食品仓库管理人员",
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
        "auditStatus":"HAS_AUDIT",
        "startTime":"2019-08-12 12:00:00",
        "endTime":"2019-10-12 12:00:00",
        "expireTime":"2019-10-12 12:00:00",
        "read":true,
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
    | email     |String|  | 邮箱|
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
    | startTime     |Date|  | 开始时间|
    | endTime     |Date|  | 结束时间|
    | expireTime     |Date|  | 过期时间|
    | read     |Boolean|  | 是否已读|
    | jobId     |Long|  | 招聘ID|





