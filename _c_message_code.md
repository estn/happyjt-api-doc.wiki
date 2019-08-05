## :honeybee:发送验证码

* **功能说明**     
    1.小程序端发送验证码   
    2.验证码发送成功时,返回一个stamp,该值与验证码code是对应关系,在校验验证码时需要上传该参数    

* **URL：** https://IP:PORT/customer-api/v1/message/code

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | telephone     |String| Y | 手机号码|
    | messageType     |String| Y | 验证码类型 <ul><li>BIND_TELEPHONE 绑定手机</li><li>UPDATE_PASSWORD 修改密码</li></ul>|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "stamp":"e7e75c37cae24b1698a330cd72d497dc",
            "expireTime":"2019-05-30 22:36:41"
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | stamp   |String|   | 邮戳 |
    | expireTime   |Date|   | 验证码有效期 |
