Token设计  
# api token
api-key是云后台分配给注册用户的，用户开发的所有应用中都附加该key，传输用https加密，确保key不被泄露。
# session token
用户登录成功后，后台返回一个session token，以后用户api中附加该token即可。如果token失效，后台不予响应用户请求。

