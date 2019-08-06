
## Admin数据结构

* **响应示例**

    ```json
    {
        "adminName":"18010558729",
        "name":"张三",
        "telephone":"18010558729",
        "adminRole":"ADMIN",
        "permission":"user,comment",
        "adminId":1
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| -----   |------       |
    | adminName        |String  |   | 登录账号   |
    | name        |String  |   |姓名   |
    | telephone        |String  |   | 手机   |
    | adminRole        |String  |   | 角色<ul><li>ADMIN 管理员</li><li>STAFF 业务员</li></ul>  |
    | permission        | String |   | 权限字段  |
    | adminId        |Long  |   | 管理员ID  |




