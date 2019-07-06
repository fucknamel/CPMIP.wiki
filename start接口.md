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