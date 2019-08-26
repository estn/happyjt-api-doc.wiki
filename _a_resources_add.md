## :tiger:新增资源

* **功能说明**     
    - 向服务器提交资源      
    - 文件内容直接通过File文件流的形式上传即可. 可以直接通过input type="file" 的方式上传   
   

* **URL：** https://IP:PORT/admin-api/v1/resources  

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | file     | File | Y | 文件流集合  |
    

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "url":"http://localhost:8080/resources/201807/16/ec/ec6273e183294983891134e.jpeg",
                "relativeUrl":"/resources/201807/16/ec/ec6273e18329498389113a838d46ce4e.jpeg"
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | url    | URL |  | 资源提交到服务器的绝对地址  |
    | relativeUrl    | URL |  | 资源提交到服务器的相对地址  |
