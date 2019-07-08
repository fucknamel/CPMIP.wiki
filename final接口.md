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