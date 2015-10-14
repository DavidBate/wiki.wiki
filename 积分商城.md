## 1 获取财富及商品列表

* 接口请求路径 ###

* 接口请求方式 GET

* 接口请求参数 token

* 接口返回示例 <br />
    `{
    "success": true,
    "data": "[{id:1,title:'100元话费',subTitle:'待   定',cost:'80',kv:'{iconForCost:'http://***.png'}',equals:'待 定',type:'1',icon:'http://***.png',templateId:'1',relativeLocation:'1'}]",
    "msg": null,
    "status": 200
    }`

> id:商品id <br />
> title:商品title <br />
> cost:价格<br />
> iconForCost:价格后面的icon<br />
> type:商品类型（1：话费充值，2：流量充值，3：加油卡）<br />
> icon:商品缩略图<br />
> relativeLocation:商品在模板上的位置<br />
> templateId:模板Id<br />

## 2 获取商品详细

* 接口请求路径 ###

* 接口请求方式 GET

* 接口请求参数 token, id(商品id)

* 接口返回示例<br />
`{
"success": true,
"data": "[{id:1,title:'100元话费',desciption:'商品描述',target:'绑定手机号码',cost:'80',kv:'{iconForCost:'http://***.png'}',change:'123',type:'1',picture:'http://***.png'}]",
"msg": null,
"status": 200
}`
> id:商品id<br />
> title:商品title<br />
> desciption:商品描述<br />
> cost:价格<br />
> target:(绑定的手机号码==)<br />
> iconForCost:价格后面的icon<br />
> change:购买商品后剩余(或者不足用复数表示)<br />
> type:商品类型（1：话费充值，2：流量充值，3：加油卡）<br />
> picture:商品介绍图<br />

## 3 积分兑换

* 接口请求路径 ###

* 接口请求方式 POST

* 接口请求参数 token,id(商品id),target(目标号码，手机充值或者流量充值就是手机号)

* 接口返回示例<br/>
成功：<br/>
`{
"success": true,
"data": "",
"msg": null,
"status": 200
}`<br/>
失败<br/>
`{
"success": false,
"data": "",
"msg": "余额不足",
"status": 765
}`
> status:765 msg:余额不足；<br/>
> status:500 msg:网络错误；<br/>
> status:766 msg:手机号码有误；<br/>
> status:767 msg:参数有误；<br/>