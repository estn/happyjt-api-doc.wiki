## :whale: 创建招聘信息

* **功能说明**     
    - 用户新增招聘信息     
    - 招聘信息需要支付并且审核后才能显示在客户端   
    - 填写招聘信息后会直接返回支付相关的信息.用于用户支付

* **URL：** https://IP:PORT/user-api/v1/job/create

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | userId     |Long| Y | 用户ID|
    | title     |String| Y | 招聘标题|
    | thumbnail     |String| Y | 缩略图|
    | salary     |String| Y | 薪资待遇|
    | email     |String| Y | 邮箱|
    | companyName     |String| Y | 公司名称|
    | companyAddress     |String| Y | 公司地址|
    | needNumber     |Integer| Y | 招聘人数|
    | workAddress     |String| Y | 工作地址|
    | description     |String| Y | 岗位详情|
    | workContent     |String| Y | 工作内容|
    | startTime     |Date|  | 开始时间|
    | endTime     |Date|  | 结束时间|
    | welfare     |String| Y | 福利待遇|


* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "jobId":1,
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
    | jobId   |Long|   |  |
    | requestPayment   |Object|   | 微信支付信息 |
