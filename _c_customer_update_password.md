## :honeybee: 更新用户密码

* **功能说明**     
    1. 更新用户密码    

* **URL：** https://IP:PORT/customer-api/v1/customer/password

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**
* 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | customerId     |Long| Y | 客户ID|
    | telephone     |String|  | 手机号码|
    | password     |String|  | 新密码|
    | stamp     |String|  | 短信验证码邮戳|
    | code     |String|  | 短信验证码|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":true
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |Boolean|   | |
