#### 自定义模版文字识别
> POST /v1/ocr/file/template?platform=Wechat

**请求参数**

|字段名|字段类型|是否必填|描述|
|:---|:---|:---|:----|
|platform|String|是|票据来源平台：Wechat，Alipay|
|file|File|是|需要CCR的图片|

**返回参数**

|字段|类型|描述|
|:--|:--|:--|
|imageHash|Integer|base64.hashCode()|
|ret|Array<Object>|识别结果|
|templateSign|String|模版Id|
|templateName|String|模版名称|
|logId|String|BaiduAI接口调用唯一标示|

**ret**

|字段|类型|描述|
|:--|:--|:--|
|word|String|识别结果
|wordName|String|字段名称|
|location|Object|位置信息|

返回参数示例：
```
{
    "imageHash": 765442765,
    "ret": [
        {
            "location": {
                "left": 216,
                "top": 489,
                "width": 464,
                "height": 75
            },
            "word": "支付码:371457顺来缘饺子(6737117040907140749)",
            "word_name": "商品"
        },
        {
            "location": {
                "left": 222,
                "top": 654,
                "width": 276,
                "height": 32
            },
            "word": "2019-09-1612:14:58",
            "word_name": "支付时间"
        },
        {
            "location": {
                "left": 285,
                "top": 155,
                "width": 175,
                "height": 38
            },
            "word": "顺来缘饺子",
            "word_name": "商家名称"
        },
        {
            "location": {
                "left": 218,
                "top": 435,
                "width": 268,
                "height": 25
            },
            "word": "Payment successful",
            "word_name": "交易状态"
        },
        {
            "location": {
                "left": 218,
                "top": 592,
                "width": 260,
                "height": 34
            },
            "word": "北京展望未来小吃部",
            "word_name": "商户全称"
        },
        {
            "location": {
                "left": 219,
                "top": 774,
                "width": 462,
                "height": 69
            },
            "word": "4200000377201909160784986715",
            "word_name": "交易单号"
        },
        {
            "location": {
                "left": 185,
                "top": 1076,
                "width": 376,
                "height": 24
            },
            "word": "OP6737117040940686989",
            "word_name": "商家订单号"
        },
        {
            "location": {
                "left": 320,
                "top": 232,
                "width": 143,
                "height": 49
            },
            "word": "26.00",
            "word_name": "支付金额"
        },
        {
            "location": {
                "left": 216,
                "top": 712,
                "width": 213,
                "height": 34
            },
            "word": "招商银行(9068)",
            "word_name": "支付方式"
        }
    ],
    "templateSign": "0a94216f20c954bfe5759f3ab0529d20",
    "templateName": "template_wechat_payment",
    "logId": "156939849592036"
}
```
