# 添加
http://www.cpmip.cn/comp/add.do  
**/comp/add.do**  
> request:POST
```html
construname
build
construction
position
reason
complaintsTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
feedback
record
deal
examine
down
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
    "msg": "添加失败"
}
```
---
# 删除
http://www.cpmip.cn/comp/delete.do  
**/comp/delete.do**  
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
http://www.cpmip.cn/news/change.do  
**/news/change.do**  
> request:POST  
(除了id项，其他每项都可以没有)
```html
id
construname
build
construction
position
reason
complaintsTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
feedback
record
deal
examine
down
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
http://www.cpmip.cn/comp/get_list.do  
**/comp/get_list.do**  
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
        "size": 4,
        "orderBy": null,
        "startRow": 1,
        "endRow": 4,
        "total": 4,
        "pages": 1,
        "list": [
            {
                "id": 1,
                "position": "南京市鼓楼区建设路",
                "complaintsTime": "2019-06-27 09:22:56",
                "deal": 1,
                "examine": 1,
                "down": 1
            },
            {
                "id": 3,
                "position": "南京市鼓楼区建设路",
                "complaintsTime": "2019-06-27 09:22:56",
                "deal": 1,
                "examine": 1,
                "down": 1
            },
            {
                "id": 4,
                "position": "南京市鼓楼区建设路",
                "complaintsTime": "2019-06-27 09:22:56",
                "deal": 1,
                "examine": 1,
                "down": 1
            },
            {
                "id": 5,
                "position": "华迪",
                "complaintsTime": "2019-07-01 14:00:00",
                "deal": 0,
                "examine": 0,
                "down": 0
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