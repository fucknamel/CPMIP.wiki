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