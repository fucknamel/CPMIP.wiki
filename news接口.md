# 添加
http://www.cpmip.cn/news/add.do  
**/news/add.do**  
> request:POST
```html
title
content
operator
publishTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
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
http://www.cpmip.cn/news/delete.do  
**/news/delete.do**  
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
title
content
operator
publishTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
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
http://www.cpmip.cn/news/get_list.do  
**/news/get_list.do**  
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
                "title": "京津冀建立工程建设标准互认机制",
                "operator": "江西人",
                "publishTime": "2019-07-08 13:13:12"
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