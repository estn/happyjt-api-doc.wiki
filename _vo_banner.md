
## Job数据结构

* **响应示例**

    ```json
    {
        "targetId":3,
        "sourceType":"SERVE",
        "subSourceType":"SERVE_ACTIVITY",
        "title":"巩固机构改革成果 开创全面深化改革新局面",
        "thumbnail":"http://localhost:8080/file/happyjt/resources/abcd.png",
        "sequence":1,
        "bannerId":1
    }
    ```

* **响应参数**
  
    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| -----   |------       |
    | targetId     |Long|  | Banner目标ID|
    | sourceType     |String|  | Banner来源<ul><li>ARTICLE 文章</li><li>SERVE 服务</li><li>JOB 招聘</li></ul>|
    | subSourceType     |String|  | Banner来源<ul><li>ARTICLE 文章</li><li>JOB 招聘</li><li>SERVE_ACTIVITY 服务活动</li><li>SERVE_COURSE 服务课程</li></ul>|
    | title     |String|  | 招聘标题|
    | thumbnail     |String|  | 缩略图|
    | sequence     |Double|  | 序号|
    | bannerId     |Long|  | 招聘ID|





