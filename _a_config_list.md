## :tiger:配置信息接口

* **功能说明**     
    1.返回系统所有的配置信息   

* **URL：** https://IP:PORT/admin-api/v1/config/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 
  
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | pageIndex     |Integer| Y | |
    | pageSize     |Integer| Y | |

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "pageIndex":1,
            "pageSize":1,
            "pageCount":1,
            "totalCount":1,
            "domains":[
                {
                    "configType":"COMMUNITY",
                    "value":"幸福社区,怡静湖小区",
                    "title":"系统小区",
                    "remark":"系统全部小区",
                    "configId":1
                }
            ]
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | domains   |List<[Config](_vo_config)>|   | 参数列表 |
 
