
## Config数据结构

* **响应示例**

    ```json
    {
        "configType":"COMMUNITY",
        "value":"幸福社区,怡静湖小区",
        "title":"系统小区",
        "remark":"系统全部小区",
        "configId":1
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| -----   |------       |
    | configType   |String|   | 参数key|
    | value   |String|   | 参数值 |
    | title   |String| Y  | 参数标题 |
    | configId   |Long|   | 参数ID |


**[configType]()**

    COMMUNITY 社区集合
    SERVICE_PHONE 联系客服电话
    HELP_PAGE 帮助页
