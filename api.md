FORMAT: 1A
HOST: https://api.smartgates.net

# SmartGates

# Group 验证码

## 图形验证码 [/authcode]

返回图形base64的数据;验证码通过session传递.

### 获取验证码 [GET]

+ Response 200 (text/plain)

        data:image/png;base64 fsdsdfdswaexdxfsfsldjflksdjfks
        
## 手机短信验证码 [/smscode]

### 申请短信验证码 [POST]

+ Request (applicaton/json)
    
        {
            "tel": "12345678901"
        }
        
+ Response 204

# Group 账号

账号接口

## 注册 [/signup]

### 注册 [POST]

+ Request (application/json)

        {
            "tel": "13581849461",
            "password": "1234567890",
            "authcode": "qweasdzxc"
        }

+ Response 201 (application/json)

    + Headers
            
            Location: /users/user_id
        
    + Body

            {
                "success": true,
                "error": {
                    "code": 111,
                    "msg": "密码错误"
                },
                "data": {
                    "id"： "",
                    "name": "",
                    "tel": "",
                    "token": "",
                    "created": 1415203908,
                }
            }
        
## 登陆 [/signin]

### 登陆 [POST]

+ Request (application/json)

        {
            "tel": "13581849461",
            "password": "1234567890",
            "authcode": "qweasdzxc"
        }
        
+ Response 200 (application/json)

        {
            "success": true,
            "error": {
                "code": 111,
                "msg": "密码错误"
            },
            "data": {
                "id"： "",
                "name": "",
                "tel": "",
                "token": "",
                "created": ""
            }
        }
        
## 登出 [/logout/{user_id}]

+ Parameters
    + user_id (string) - 用户ID

### 登出 [POST]

+ Response 200 (application/json)

        {
            "success": true
        }

## 账号 [/users/{user_id}]

+ Parameters
    + user_id (string) - 用户ID

### 获取用户信息 [GET]

+ Response 200 (application/json)

        {
            "success": true,
            "data": {
                "id"： "",
                "name": "",
                "tel": "",
                "created": 1415203908,
            }
        }

### 修改账号信息 [POST]

+ Request (application/json)

        {
            "id"： "",
            "name": "",
            "tel": "",
        }

+ Response 200 (applicaion/json)

        {
            "success": true,
            "error": {
                "code": 111,
                "msg": "修改错误"
            }
        }

## 密码 [/users/{user_id}/password]

+ Parameters
    + user_id (string) - 用户ID

### 修改密码 [POST]

+ Request (applicaton/json)
    
        {
            "password": ""
            "newpassword": ""
        }

+ Response 200 (application/json)

        {
            "success": true,
            "error": {
                "code": 111,
                "msg": "密码错误"
            }
        }

## api-token [/users/{user_id}/apitoken]

+ Parameters
    + user_id (string) - 用户ID

### 获取api-token [GET]

+ Response 200 (application/json)

        {
            "success": true,
            "token": "dsssssssssssssdfsdfs"
        }
        
## 模板集合 [/users/{user_id}/templates]

+ Parameters
    + user_id (string) - 用户ID

### 罗列用户下所有模板 [GET]

+ Response 200 (application/json)

        {
            "success": true,
            "data": [
                {
                    "id": "",
                    "name": ""
                },
                {
                    "id": "",
                    "name": ""
                }
            ]
        }
        
## 应用集合 [/users/{user_id}/apps]

+ Parameters
    + user_id (string) - 用户ID

### 罗列用户下所有应用 [GET]

+ Response 200 (application/json)

        {
            "success": true,
            "data": [
                {
                    "id": "",
                    "name": "",
                    "icon": "",
                    "url": "",
                    "describe": ""
                },
                {
                    "id": "",
                    "name": "",
                    "icon": "",
                    "url": "",
                    "describe": ""
                }
            ]
        }

# Group 模板

## 模板集合 [/templates]

### 罗列模板 [GET]

+ Response 200 (application/json)

        {
            "success": true,
            "data": [
                {
                    "id": "",
                    "url"："",
                    "name": ""
                },
                {
                    "id": "",
                    "url"："",
                    "name": ""
                }
            ]
        }

### 创建模板 [POST]

+ Request (applicaton/json)

        {
            "name": "模板名称"
        }

+ Response 201 (application/json)

    + Headers
    
            Location: /templates/template_id

    + Body
    
            {
                "success": true,
                "data": [
                    {
                        "id": "",
                        "url"："",
                        "name": ""
                    },
                    {
                        "id": "",
                        "url"："",
                        "name": ""
                    }
                ]
            }

## 模板 [/templates/{template_id}]

+ Parameters
    + template_id (string) - 模板ID

### 删除模板 [DELETE]

+ Response 204

## 启动图层 [/templates/{template_id}/startlayer?type=0]

+ Parameters
    + template_id (string) - 模板ID

### 获取启动图层 [GET]

+ Response 200 (application/json)

    + Attributes (object)
        + data (object)
            - name (string) - 图层名称
            - content (string) - 图层内容

            + Body
            {
                "data": {
                    "name": "",
                    "content": ""
                }
            }

## 模板图层集合 [/templates/{template_id}/layers]

+ Parameters
    + template_id (string) - 模板ID

### 罗列图层 [GET]

+ Response 200 (application/json)
        
        {
            "data": [
                {
                    "type": "图层类型",
                    "name": "图层名称"
                }
            ]
        }

### 添加图层 [POST]

+ Request (application/json)

        {
            "type": "图层类型",
            "name": "图层名称"
        }

+ Response 200 (application/json)

        {
            "success": true
        }
        
## 模板图层 [/templates/{template_id}/layers/{layer_name}]

+ Parameters
    + template_id (string) - 模板ID
    + layer_name (string) - 图层名称

### 获取图层详细信息 [GET]

+ Response 200 (application/json)

        {
            "data": {
                "type": "",
                "name": "",
                "content": ""
            }
        }


### 删除图层 [DELETE]

+ Response 204

## 模板硬设集合 [/templates/{template_id}/hards]

+ Parameters
    + template_id (string) - 模板ID

### 罗列硬设 [GET]

+ Response 200 (application/json)
        
        {
            "data": [
                {
                    "devtype": "设备类型",
                    "devid":  {
                        "sflg": "",
                        "epindex": "", 
                        "devindex": "", 
                        "subindex": ""
                    },
                    "devname": "设备名称"
                }
            ]
        }

### 添加硬设 [POST]

+ Response 200 (application/json)

        {
            "success": true
        }

## 模板软设集合 [/templates/{template_id}/softs]

+ Parameters
    + template_id (string) - 模板ID

### 罗列软设 [GET]

+ Response 200 (application/json)
        
        {
            "data": [
                {
                    "devtype": "设备类型",
                    "devid":  {
                        "sflg": "",
                        "epindex": "", 
                        "devindex": "", 
                        "subindex": ""
                    },
                    "devname": "设备名称"
                }
            ]
        }

## 模板联动集合 [/templates/{template_id}/linkages]

+ Parameters
    + template_id (string) - 模板ID

### 罗列联动 [GET]

+ Response 200 (application/json)
        
        {
            "data": [
                {
                    "in_dev": "输入设备名称"，
                    "in_offset": "输入设备offset"，
                    "out_dev": "输出设备名称"，
                    "out_offset": "输出设备offset"
                }
            ]
        }

## 模板分类 [/templates/url]

返回的分类url,可以直接附加在资源上面，再次获取下一级url

+ 举例 有个分类为 /aaa/bbb
    - /templates/url 返回 /aaa
    - /templates/url/aaa 返回 /bbb

### 获取分类子集 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "url": ""
                }
            ]
        }

# Group 应用

应用接口

## 应用 [/apps/{app_id}]

+ Parameters
    + app_id (string) - 应用ID

### 删除应用 [DELETE]

+ Response 204

### 获取应用基本信息 [GET]

+ Response 200 (application/json)

        {
            "data": {
                "id": "应用ID",
                "name": "应用名称",
                "discribe": "应用描述",
                "url": "应用目录",
                "created": "2015/12/07",
                "server": {
                    "ip": "192.168.0.1",
                    "id": "123456"
                }
            }
        }

### 修改应用基本信息 [PUT]

+ Request (application/json)

        {
            "data": {
                "id": "应用ID",
                "name": "应用名称",
                "discribe": "应用描述",
                "url": "应用目录",
                "created": "2015/12/07",
                "server": {
                    "ip": "192.168.0.1",
                    "id": "123456"
            }
        }

+ Response 200 (application/json)

        {
            "success": true
        }
        
## 另存为模板 [/apps/{app_id}/savetotemplate]

+ Parameters
    + app_id (string) - 应用ID

### 另存为模板 [POST]

+ Response 200 (application/json)

        {
            "success": true
        }

## 应用下设备 [/apps/{app_id}/devs]

+ Parameters
    + app_id (string) - 应用ID

### 罗列应用下所有设备 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "devtype": "设备类型",
                    "devid": {
                        "sflg": "", 
                        "epindex": "", 
                        "devindex": "", 
                        "subindex": ""
                    },
                    "devname": "设备名称",
                    "linkname": "在模板中的设备名称"
                }
            ]
        }

### 绑定设备 [POST]

+ Request (application/json)

        {
            "devtype": "设备类型",
            "devid": 
            {
                "sflg": "", 
                "epindex": "", 
                "devindex": "", 
                "subindex": ""
            },
            "devname": "设备名称",
            "linkname": "设备在模板中的名称"
        }

+ Response 200 (application/json)

        {
            "data": {
                "devtype": "设备类型",
                "devid": {
                    "sflg": "", 
                    "epindex": "", 
                    "devindex": "", 
                    "subindex": ""
                },
                "devname": "设备名称",
                "linkname": "在模板中的设备名称"
            }
        }
        
### 绑定的设备 [/apps/{app_id}/devs/{dev_id}]

+ Parameters
    + app_id (string) - 应用ID
    + dev_id (string) - 设备ID

### 解绑设备 [DELETE]

+ Response 200 (application/json)

        {
            "success": true
        }

## 应用下的级联网关集合 [/apps/{app_id}/cascadegates]

+ Parameters
    + app_id (string) - 应用ID

### 罗列级联网关 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "ip": "",
                    "id": "",
                    "devs": [
                        {
                            "devid": "",
                            "devtype": ""
                        }
                    ]
                }
            ]
        }

### 添加级联网关 [POST]

+ Request (application/json)

        {
            "ip": "",
            "id": "",
            "devs": []
        }

+ Response 200 (application/json)

    + Headers
        
            Location: /apps/{app_id}/cascadegates/{gate_id}
    
    + Body

            {
                "success": true
            }

## 应用下的级联网关 [/apps/{app_id}/cascadegates/{gate_id}]

+ Parameters
    + app_id (string) - 应用ID
    + gate_id (string) - 网关ID

### 删除级联的上级网关 [DELETE]

+ Response 204

### 修改级联的上级网关基本信息 [PUT]

+ Request (application/json)

        {
            "ip": "",
            "id": ""
        }

+ Response 200 (application/json)

        {
            "success": true
        }

## 级联网关下的设备集合 [/apps/{app_id}/cascadegates/{gate_id}/devs]

+ Parameters
    + app_id (string) - 应用ID
    + gate_id (string) - 网关ID

### 罗列级联网关下的设备 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "devtype": "",
                    "devid": ""
                }
            ]
        }

### 添加设备到级联网关 [POST]

+ Request (application/json)

        {
            "devid": "",
            "devtype": ""
        }
        
+ Response 200 (application/json)

        {
            "success": true
        }

## 级联网关下的设备 [/apps/{app_id}/cascadegates/{gate_id}/devs/{dev_id}]

+ Parameters
    + app_id (string) - 应用ID
    + gate_id (string) - 网关ID
    + dev_id (string) - 设备ID

### 删除设备 [DELETE]

+ Response 204

## 应用下的角色集合 [/apps/{app_id}/roles]

+ Parameters
    + app_id (string) - 应用ID

### 罗列应用下的集群网关 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "name": "角色名称",
                    "attlayers": [
                        {
                            "name": "图层名称"
                        }
                    ],
                    "attdevs": [
                        {
                            "devid"："",
                            "devtype": ""
                        }
                    ],
                    "invitecode": [
                        {
                            "id": "邀请码ID",
                            "status": "状态"
                        }
                    ]
                }
            ]
        }

### 添加角色 [POST]

+ Request (application/json)

        {
            "name": ""
        }

+ Response 200 (application/json)

        {
            "success": true
        }

## 应用下的角色 [/apps/{app_id}/roles/{role_name}]

+ Parameters
    + app_id (string) - 应用ID
    + role_name  (string) - 角色名称

### 删除角色 [DELETE]

+ Response 204

## 角色下的邀请码集合 [/apps/{app_id}/roles/{role_name}/invitecodes]

+ Parameters
    + app_id (string) - 应用ID
    + role_name  (string) - 角色名称

### 获取角色下所有邀请码 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "id": "邀请码ID",
                    "status": "状态"
                }
            ]
        }

### 生成邀请码 [POST]

+ Response 200 (application/json)

        {
            "data": {
                "id": "邀请码ID",
                "status": "状态"
            }
        }

## 角色下的邀请码 [/apps/{app_id}/roles/{role_name}/invitecodes/{invite_id}]

+ Parameters
    + app_id (string) - 应用ID
    + role_name  (string) - 角色名称
    + invite_id (string) - 邀请码ID

### 删除指定的邀请码 [DELETE]

+ Response 204

### 使能指定的邀请码 [POST]

+ Request (application/json)

        {
            "status": ""
        }

+ Response 200 (application/json)

## 指定角色下关注的图层集合 [/apps/{app_id}/roles/{role_name}/attlayers]

+ Parameters
    + app_id (string) - 应用ID
    + role_name  (string) - 角色名称

### 罗列图层 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "name": "图层名称"
                }
            ]
        }

### 添加图层 [POST]

+ Request (applicaion/json)

        {
            "name": "图层名称"
        }

+ Response 200 (application/json)

        {
            "success": true
        }
## 角色下关注的图层 [/apps/{app_id}/roles/{role_name}/attlayers/{layer_name}]

+ Parameters
    + app_id (string) - 应用ID
    + role_name  (string) - 角色名称
    + layer_name (string) - 图层名称

### 删除图层 [DELETE]

+ Response 204

## 指定角色下关注的硬件设备集合 [/apps/{app_id}/roles/{role_name}/attdevs]

+ Parameters
    + app_id (string) - 应用ID
    + role_name  (string) - 角色名称

### 罗列设备 [GET]

+ Response 200 (application/json)

        {
            "data": [
                {
                    "devid"："",
                    "devtype": ""
                }
            ]
        }

### 添加设备 [POST]

+ Request (applicaion/json)

        {
            "devid"："",
            "devtype": ""
        }

+ Response 200 (application/json)

        {
            "success": true
        }

## 角色下关注的设备 [/apps/{app_id}/roles/{role_name}/attdevs/{dev_id}]

+ Parameters
    + app_id (string) - 应用ID
    + role_name (string) - 角色名称
    + dev_id (string) - 设备ID

### 删除设备 [DELETE]

+ Response 204

# Group 其他

## 单一设备集合 [/singledevs]

### 添加单一设备 [POST]

+ Request (application/json)

        {
            "devtype": "",
            "devname": "",
            "devid": {}
        }

+ Response 200 (application/json)

        {
            "success": true
        }

## 删除单一设备 [/singledevs/{dev_id}]

+ Parameters
    + dev_id (string) - 设备ID

+ Response 204

