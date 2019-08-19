## :whale: 支付招聘信息

* **功能说明**     
    - 用户支付招聘信息       

* **URL：** https://IP:PORT/user-api/v1/job/pay

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | jobId     |Long| Y | 招聘ID|
    

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "orderNo":"201906170776080505",
            "requestPayment":{
                "timeStamp":"1560868359",
                "package":"prepay_id=wx18223239335918690df7f1bb1383125000",
                "paySign":"82c50d5a62a8c29076af9a76571ac053",
                "signType":"MD5",
                "nonceStr":"20b26bdced164580b35b3ee6f4715140"
            }
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | orderNo   |String|   | 订单编号 |
    | requestPayment   |Object|   | 微信支付信息 |
