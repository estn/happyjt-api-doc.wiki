
## Serve数据结构

* **响应示例**

    ```json
    {
        "provider":{
            "name":"金堂图书馆",
            "thumbnail":"http://localhost:8080/file/happyjt/resources/abcdefg.png",
            "summary":"壹悦书吧,欢迎免费阅读",
            "address":"金茂街288号",
            "telephone":"18010558729",
            "hours":"工作日: 08:00-20:00",
            "detail":"提供各种少儿阅读书籍",
            "lng":"104.152279",
            "lat":"30.61209",
            "viewCount":2,
            "score":5,
            "sequence":1,
            "providerId":1
        },
        "serveType":"COURSE",
        "title":"图书馆使用",
        "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
        "summary":"金堂图书馆,为广大市民开放. 欢迎市民前往",
        "detail":"金堂县图书馆作为金堂的文化信息资源中心库，以开放的格局推进公益服务，全馆实行免费开放、免证阅览；",
        "address":"金茂街288号",
        "images":"http://localhost:8080/file/happyjt/resources/abcd.png,http://localhost:8080/file/happyjt/resources/2.png,http://localhost:8080/file/happyjt/resources/3.png",
        "totalNumber":100,
        "numberPerTimes":1,
        "usageTimes":1,
        "activityCancelHours":3,
        "activityBookHours":2,
        "courseBookStartTime":"2019-07-23 12:00:00",
        "courseBookEndTime":"2019-09-01 12:00:00",
        "serveStartTime":"2019-07-23 12:00:00",
        "serveEndTime":"2019-09-01 12:00:00",
        "courseClassTime":"每周周一上午9点到12点",
        "publishStatus":"HAS_PUBLISH",
        "publishTime":"2019-09-01 12:00:00",
        "banner":true,
        "favorite":false,
        "comment":false,
        "serveId":2
    }
    ```

* **响应参数**

    |   名称   |值类型 | 是否为空 | 描述          |
    | ------  | ------ | ------   | ------        |
    | provider     |[Provider](_vo_provider)|  | 功能中心|
    | serveType     |String|  | 服务类型 <ul><li>ACTIVITY 活动</li><li>COURSE 课程</li></ul> |
    | title     |String|  | 服务标题|
    | thumbnail     |String|  | 缩略图|
    | summary     |String|  | 简介|
    | detail     |String|  | 内容|
    | address     |String|  | 地址|
    | images     |String[]|  | 图集|
    | totalNumber     |Integer|  | 预约人数|
    | numberPerTimes     |Integer|  | 每次人数|
    | usageTimes     |Integer|  | 使用次数|
    | serveStartTime     |Date| Y | 服务开始时间|
    | serveEndTime     |Date| Y | 服务结束时间|
    | activityBookHours     |Integer| Y | **活动**提前几小时可取消|
    | activityCancelHours     |Integer| Y | **活动**提前预订时间|
    | courseBookStartTime     |Date| Y | **课程**预约开始时间|
    | courseBookEndTime     |Date| Y | **课程**预约结束时间|
    | courseClassTime     |String| Y | **课程**上课时间描述|
    | publishStatus     |String|  | 发布状态<ul><li>NONE_PUBLISH 未发布</li><li>HAS_PUBLISH 已发布</li><li>OFFLINE 下架</li><li>EXPIRED 已过期</li></ul>|
    | publishTime     |String| Y | 发布时间|
    | banner     |Boolean|  | 是否Banner|
    | favorite     |Boolean|  | 是否收藏|
    | comment     |Boolean|  | 是否评论|
    | serveId     |Long|  | 服务ID|
