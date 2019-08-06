## :tiger: 新增管理员

* **功能说明**     
    - 新增后台管理员  

* **URL：** https://IP:PORT/admin-api/v1/admin/create

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | adminName     |String| Y | 用户名|
    | password     |String| Y | 密码|
    | name     |String|  | 姓名|
    | telephone     |String|  | 手机号|
    | permission     |String|  | 权限|
    | adminRole     |String| Y | 角色<ul><li>ADMIN 管理员</li><li>STAFF 业务员</li></ul>|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "adminName":"18010558730",
            "name":"张三",
            "telephone":"18010558729",
            "adminRole":"ADMIN",
            "permission":"user,comment",
            "adminId":2
        }
    }
    
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Admin](_vo_admin)|   | 管理员信息 |
