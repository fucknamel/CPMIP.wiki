# 添加
http://www.cpmip.cn/start/add.do  
**/start/add.do**  
> request:POST
```html
construname
position
area
type
money
startTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
finalTime (同上)
builder
buildername
builderPhone
construction
constructioner
constructionerPhone
submitTime (同上)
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
http://www.cpmip.cn/start/delete.do  
**/start/delete.do**  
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
http://www.cpmip.cn/start/change.do  
**/start/change.do**  
> request:POST  
(除了id项，其他每项都可以没有)
```html
id
construname
position
area
type
money
startTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
finalTime (同上)
builder
buildername
builderPhone
construction
constructioner
constructionerPhone
submitTime (同上)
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
#  查询
http://www.cpmip.cn/start/get_list.do  
**/start/get_list.do**  
> request:POST  
(每项都可以没有)
```html
pageNum (第几页，不传参数则默认值为1，即默认第一页)
pageSize (每页多少条消息，不传参数默认为10，即每页10条消息)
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
                "id": 2016070101,
                "construname": "雨剑楼盘",
                "position": "深圳市南山区中山大道63号",
                "startTime": "2019-07-06 11:00:49",
                "builder": "吴倩建筑公司",
                "construction": "五一施工公司"
            },
            {
                "id": 2016070103,
                "construname": "你妈死了",
                "position": "深圳市南山区中山大道63号",
                "startTime": "2019-07-06 19:36:01",
                "builder": "吴倩建筑公司",
                "construction": "五一施工公司"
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
无
```
---