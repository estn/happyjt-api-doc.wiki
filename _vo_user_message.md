
## UserMessage数据结构

* **响应示例**

    ```json
    {
        "userMessageType":"ADMIN_CANCEL_ACTIVITY",
        "userId":17,
        "providerId":5,
        "targetId":33,
        "sendName":"艾比力科技乐园",
        "sendTime":"2019-09-19 11:16:47",
        "content":"很抱歉， 您预约的于2019-09-18 09:28:00的测试因为意外情况已被艾比力科技乐园取消了，如有疑问，请致电提供方17630213295",
        "userMessageId":1
    }
    ```


ADMIN_CANCEL_ACTIVITY,
    ADMIN_CANCEL_COURSE,
    JOB_AUDIT,
    JOB_FAIL_AUDIT,
    REMAIN_ONE_DAY_ACTIVITY,
    REMAIN_TWO_HOUR_ACTIVITY,
    REMAIN_ONE_DAY_COURSE,
    REMAIN_TWO_HOUR_COURSE,

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| -----   |------       |
    | userMessageType     |String|  | 消息类型<ul><li>ADMIN_CANCEL_ACTIVITY 管理员取消活动</li><li>ADMIN_CANCEL_COURSE 管理员取消课程</li><li>JOB_AUDIT 审核通过</li><li>JOB_FAIL_AUDIT 审核失败</li><li>REMAIN_ONE_DAY_ACTIVITY 活动24小时提醒</li><li>REMAIN_TWO_HOUR_ACTIVITY 活动2小时提醒</li><li>REMAIN_ONE_DAY_COURSE 课程24小时提醒</li><li>REMAIN_TWO_HOUR_COURSE 课程2小时提醒</li></ul>|
    | userId     |Long|  | 用户ID|
    | providerId     |Long|  | 服务方ID|
    | targetId     |Long|  | 目标关联对象ID|
    | sendName     |String|  | 名称|
    | content     |String|  | 消息内容|
    | userMessageId     |Long|  | 用户消息ID|
    





