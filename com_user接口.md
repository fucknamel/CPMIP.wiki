# 登陆
http://www.cpmip.cn/com_user/login.do  
**/com_user/login.do**  
> request:POST
```html
username
password
```
> response

success
```html
{
    "status": 0,
    "msg": "登录成功",
    "data": {
        "id": 1,
        "name": "红丝绒建筑工程有限公司",
        "role": 0
    }
}
```
fail
```html
{
    "status": 1,
    "msg": "密码错误"
}
```
---
# 登出
http://www.cpmip.cn/com_user/logout.do  
**/com_user/logout.do**  
> request:POST
```html
无参数
```
> response

success
```html
{
    "status": 0
}

```
fail
```html
{
    "status": 1
}
```
---
# 检查参数合法性
http://www.cpmip.cn/com_user/check_valid.do  
**/com_user/check_valid.do**  
> request:POST
```html
str
type: name/orgcode
```
> response

success
```html
{
    "status": 0,
    "msg": "校验成功"
}

```
fail
```html
{
    "status": 1,
    "msg": "组织机构代码已存在"
}

```
---
# 注册
http://www.cpmip.cn/com_user/register.do  
**/com_user/register.do**  
> request:POST
```html
company: 0/1
ecotype
name
password
province
city
district
street
detailed
orgcode
legaler
legalerPhone
contracter
contracterPhone
```
> response

success
```html
{
    "status": 0,
    "msg": "注册成功"
}
```
fail
```html
{
    "status": 1,
    "msg": "注册失败"
}
```
---
# 获取用户信息
http://www.cpmip.cn/com_user/get_user_info.do  
**/com_user/get_user_info.do**  
> request:POST
```html
无参数
```
> response

success
```html
{
    "status": 0,
    "data": {
        "id": 1,
        "company": 0,
        "ecotype": "有限公司",
        "name": "红丝绒建筑工程有限公司",
        "password": "",
        "province": "四川省",
        "city": "成都",
        "district": "武侯区",
        "street": "第一街道",
        "detailed": "5号",
        "orgcode": "995106041234567890",
        "legaler": "姜涩琪",
        "legalerPhone": "15903567893",
        "contracter": "金艺琳",
        "contracterPhone": "13786950854",
        "question": null,
        "answer": null,
        "createTime": 1561612616000,
        "updateTime": 1561612616000
    }
}

```
fail
```html
{
    "status": 1,
    "msg": "用户未登录，无法获取当前用户信息"
}
{
    "status": 1,
    "msg": "登陆用户ROLE错误"
}
```
---