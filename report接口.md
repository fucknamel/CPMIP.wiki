# 添加
http://www.cpmip.cn/report/add.do  
**/report/add.do**  
> request:POST
```html
construname
position
money
area
reportTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
buildname
builder
builderPhone
construction
constructioner
constructionerPhone
qsadname
qsader
qsaderPhone
standard1
standard2
standard3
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
http://www.cpmip.cn/report/delete.do  
**/report/delete.do**  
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
http://www.cpmip.cn/report/change.do  
**/report/change.do**  
> request:POST  
(除了id项，其他每项都可以没有)
```html
id
construname
position
money
area
reportTime (格式：yyyy-MM-dd HH:mm:ss 例子：2019-06-27 11:09:15)
buildname
builder
builderPhone
construction
constructioner
constructionerPhone
qsadname
qsader
qsaderPhone
standard1
standard2
standard3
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
http://www.cpmip.cn/report/get_list.do  
**/report/get_list.do**  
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
                "construname": "玫瑰公馆建设工程项目",
                "position": "南京市鼓楼区建设路",
                "buildname": "TVSQ建筑有限公司",
                "construction": "芒果建筑公司"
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
#  获取详细信息
http://www.cpmip.cn/report/get_detail.do  
**/report/get_detail.do**  
> request:POST  
```html
reportId
```
> response

success
```html
{
    "status": 0,
    "data": {
        "id": 1,
        "construname": "玫瑰公馆建设工程项目",
        "position": "南京市鼓楼区建设路",
        "money": 1000,
        "area": "5000",
        "reportTime": "2017-03-01 08:14:10",
        "buildname": "TVSQ建筑有限公司",
        "builder": "金在中",
        "builderPhone": "15903457869",
        "construction": "芒果建筑公司",
        "constructioner": "达州人柏翔",
        "constructionerPhone": "13978069857",
        "qsadname": "南京市鼓楼区质量监督管理部门",
        "qsader": "宋茜",
        "qsaderPhone": "18703690079",
        "standard1": "较好执行。",
        "standard2": "较好执行。",
        "standard3": "较好执行。"
    }
}

```
fail
```html
{
    "status": 1,
    "msg": "新闻不存在或参数错误"
}
{
    "status": 2,
    "msg": "ILLEGAL_ARGUMENT"
}

```
---