### 1 获取所有的模板列表

* 接口请求路径/bops/message/sms/getTemplates

* 接口请求方式 GET

* 接口请求参数 none

* 接口返回示例

    {
    "success": true,
    "msg": "SUCCESS",
    "data": "[{\"type\":1,\"template\":\"尊敬的*医生，$$就可以获得$$的资格。\",\"required\":\"name\"}]",
    "code": 200,
    "cause": null
    }

### 2 校验所选模板和输入参数并返回demo模板

* 接口请求路径/bops/message/sms/getDemo

* 接口请求方式 GET

* 接口请求参数 templateType(int,模板类型,1接口返回的type值)；param(json String, {"param1":"d","param2":"t"},param1和param2是接口1中template中的自定义参数);uri(String,xls资源本地路径) 

* 接口返回示例

{
"success": false,
"msg": "param2 is empty",
"data": "",
"code": 500,
"cause": ""
}

{
"success": true,
"msg": "SUCCESS",
"data": "尊敬的Doc Shinemo医生，tt就可以获得yy的资格。",
"code": 200,
"cause": null
}

### 3 增加一个短信发送任务

* 接口请求路径/bops/message/sms/addTask

* 接口请求方式 POST

* 接口请求参数 templateType(int,模板类型,1接口返回的type值)；param(json String, {"param1":"d","param2":"t"},param1和param2是接口1中template中的自定义参数);uri(String,xls资源本地路径) ;sendDate(string,短信发送时间)

* 接口返回示例


{
"success": true,
"msg": "SUCCESS",
"data": "id",
"code": 200,
"cause": null
}


### 4 获取所有任务列表

* 接口请求路径/bops/message/sms/getAllTasks

* 接口请求方式 GET、

* 接口请求参数 none

* 接口返回示例


{
"success": true,
"msg": "SUCCESS",
"data": "[jsonString]",
"code": 200,
"cause": null
}

### 5 获取单个任务

* 接口请求路径/bops/message/sms/getTask

* 接口请求方式 GET

* 接口请求参数 id

* 接口返回示例


{
"success": true,
"msg": "SUCCESS",
"data": "jsonString",
"code": 200,
"cause": null
}
