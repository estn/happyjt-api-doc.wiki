## :honeybee: 服务签到列表

* **功能说明**     
    - 获取服务签到列表    

* **URL：** https://IP:PORT/customer-api/v1/serve/sign/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | scheduleDetailId     |Long| Y | 排期ID|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "user":{
                    "nickName":"COOKIE💯💯",
                    "userNo":"201908211858306385110859",
                    "qr":"http://localhost:8080/file/happyjt/resources/201908/21/f8/f82c6effe758405185ce4e16337847a3.png",
                    "avatarUrl":"https://wx.qlogo.cn/mmopen/vi_32/DYAIOgq83eoEiczDWZlBv2hk0wMqnd8SianGpkvicUicaSibvEPu9MA9py4DheXnMvywgQ3IdtsOib9CZ1ac3CvbqfBw/132",
                    "telephone":"13540293272",
                    "bind":true,
                    "name":"测试",
                    "sex":"MALE",
                    "birthday":"1920-02-01",
                    "community":"幸福社区",
                    "address":"1212",
                    "block":false,
                    "subscribe":false,
                    "userId":2
                },
                "scheduleStartTime":"2019-10-28 16:30:00",
                "scheduleEndTime":"2019-10-28 18:31:00",
                "sign":false,
                "status":"PROGRESS",
                "signId":111
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | user |[User](_vo_user)|   | 用户信息 |
    | scheduleStartTime   |Date|   |排期开始时间  |
    | scheduleEndTime   |Date|   |排期结束时间  |
    | sign   |Boolean|   |是否签到  |
    | status   |String|   | 预订状态<ul><li>PROGRESS 进行中</li><li>CANCEL_USER 用户主动取消</li><li>CANCEL_ADMIN 管理员主动取消</li></ul> |
    | signId   |Long|   |签到ID  |

