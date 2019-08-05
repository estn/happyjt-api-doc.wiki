
## Schedule数据结构

* **响应示例**

    ```json
    {
        "providerId":1,
        "serveId":1,
        "week":2,
        "scheduleStartTime":"2019-07-31 10:00:00",
        "scheduleEndTime":"2019-07-31 12:00:00",
        "totalNumber":100,
        "bookNumber":0,
        "scheduleId":4
    }
    ```

* **响应参数**

    |   名称   |值类型 | 是否为空 | 描述          |
    | ------  | ------ | ------   | ------        |
    | providerId     |Long|  | 功能中心ID|
    | serveId     |Long|  | 服务ID|
    | week     |Integer|  | 周几|
    | scheduleStartTime     |String|  | 开始时间|
    | scheduleEndTime     |String|  | 结束时间|
    | totalNumber     |Integer|  | 总人数|
    | bookNumber     |Integer|  | 已预订人数|
    | scheduleId     |Long|  | 排期ID|
