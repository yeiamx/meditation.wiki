# 概述
1. API功能
2. API（url）格式
3. 传递参数以及返回参数（结合API功能介绍）
# homeNotification

# updateUserInfo
## 功能
更新用户信息
## 格式
urlStarter/updateUserInfo
## 参数
传递
`{userId:"xxx", userName:"xxx", password:"xxx"}`  
返回
`{status:"true"/"false"}`

# getUserInfo
## 功能
根据用户id获得用户信息
## 格式
urlStarter/getUserInfo
## 参数
传递
`{userId:"xxx"}`  
返回
`{userId:"xxx", userName:"xxx", password:"xxx"}` 

# login
## 功能
根据username 以及password判断能否登录成功
## 格式
urlStarter/login
## 参数
传递
`{userName:"xxx", password:"xxx"}`  
返回
`{status:"true/false"}` 
