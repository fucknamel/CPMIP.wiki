# 添加
http://www.cpmip.cn/zlsg/add.do  
**/zlsg/add.do**  
> request:POST
```html
construname
construction
build
happenTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
reportTime (同上)
reason
actions
position
accident
money
```
> response

success
```html
{
    "status": 0,
    "msg": "添加成功"
}
```
fail
```html
{
    "status": 1,
    "msg": "用户未登录"
}
{
    "status": 1,
    "msg": "添加失败"
}
```
---
# 删除
http://www.cpmip.cn/zlsg/delete.do  
**/zlsg/delete.do**  
> request:POST
```html
id
```
> response

success
```html
{
    "status": 0,
    "msg": "删除成功"
}
```
fail
```html
{
    "status": 1,
    "msg": "用户未登录"
}
```
---
#  修改
http://www.cpmip.cn/zlsg/change.do  
**/zlsg/change.do**  
> request:POST  
(除了id项，其他每项都可以没有)
```html
id
construname
construction
build
happenTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
reportTime (同上)
reason
actions
position
accident
money
```
> response

success
```html
{
    "status": 0,
    "msg": "修改成功"
}

```
fail
```html
{
    "status": 1,
    "msg": "用户未登录"
}
{
    "status": 1,
    "msg": "修改失败"
}

```
---
#  查询（可以按照时间查询）
http://www.cpmip.cn/zlsg/get_time_list.do  
**/zlsg/get_time_list.do**  
> request:POST  
(每项都可以没有)
```html
beginTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
endTime (同上，这两个时间参数都有且符合逻辑时才会按照时间范围查询，若没有或只有一个参数都不会按照时间范围查询，而是返回数据库中全部list)
pageNum (第几页，不传参数则默认值为1，即默认第一页)
pageSize (每页多少条消息，不传参数默认为10，即每页10条消息)
orderBy report_time_asc/report_time_desc (前者为按照report时间升序，后者降序，没有则不对结果排序)
```
> response

success
```html
{
    "status": 0,
    "data": {
        "pageNum": 1,
        "pageSize": 10,
        "size": 2,
        "orderBy": null,
        "startRow": 1,
        "endRow": 2,
        "total": 2,
        "pages": 1,
        "list": [
            {
                "id": 1,
                "construname": "玫瑰公馆建设项目",
                "position": "南京市鼓楼区建设路",
                "build": "朝阳建筑公司",
                "construction": "龙腾建设公司",
                "reportTime": "2019-06-26 10:07:05"
            },
            {
                "id": 4,
                "construname": "菊花公馆建设项目",
                "position": "南京市鼓楼区建设路",
                "build": "朝阳建筑公司",
                "construction": "龙腾建设公司",
                "reportTime": "2019-07-26 10:07:05"
            }
        ],
        "firstPage": 1,
        "prePage": 0,
        "nextPage": 0,
        "lastPage": 1,
        "isFirstPage": true,
        "isLastPage": true,
        "hasPreviousPage": false,
        "hasNextPage": false,
        "navigatePages": 8,
        "navigatepageNums": [
            1
        ]
    }
}

```
fail
```html
{
    "status": 1,
    "msg": "时间范围错误"
}

```
---