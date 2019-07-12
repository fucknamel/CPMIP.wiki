# 添加
http://www.cpmip.cn/final/add.do  
**/final/add.do**  
> request:POST
```html
construname
position
area
type
money
startid
startTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
finalTime (同上)
build
buildopinion
construction
constructionopinion
qsadname
qsadopinion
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
http://www.cpmip.cn/final/delete.do  
**/final/delete.do**  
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
http://www.cpmip.cn/final/change.do  
**/final/change.do**  
> request:POST  
(除了id项，其他每项都可以没有)
```html
id
construname
position
area
type
money
startid
startTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
finalTime (同上)
build
buildopinion
construction
constructionopinion
qsadname
qsadopinion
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
http://www.cpmip.cn/final/get_list.do  
**/final/get_list.do**  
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
        "size": 1,
        "orderBy": null,
        "startRow": 1,
        "endRow": 1,
        "total": 1,
        "pages": 1,
        "list": [
            {
                "id": 1,
                "construname": "雨剑楼盘",
                "position": "深圳市南山区中山大道63号",
                "startTime": "2017-07-01 09:00:00",
                "finalTime": "2019-06-27 15:21:39"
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