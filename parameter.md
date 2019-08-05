### 1. TOKEN
系统权限通过AccessToken进行控制. 当访问需要登录的接口时    
需要将token参数已请求头或者请求参数的形式传给后端API接口

### 2. Authorization说明
Authorization为Y表示该接口需要在登录的情况下才能调用    
在调用此类接口时需要在请求参数中增加token参数。该token参数值为登录接口返回的值

### 3. pageIndex 和 pageSize   
pageIndex:起始页(从1开始)    
pageSize:每页数(不超过100)

### 4. [Pager](_vo_pager)
pager为当请求结果为分页的情况下,会返回pager信息

### 5. 时间/日期
时间格式:"2019-07-08 12:00:00"    
日期格式:"2019-07-08"

### 6. ID
每个工程会定义各自的ID公共参数.
    
> 1. 用户API. userId为每个接口公共参数. 用户未登录的情况下可以置userId为0
> 2. 商家客户API. customId为每个接口公共参数. 客户未登录的情况下可以置customerId为0
> 3. 后台管理系统API. adminId为每个接口公共参数. 客户未登录的情况下可以置adminId为0

