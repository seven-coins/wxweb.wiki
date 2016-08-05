### 36.查询订单物流

 对应页面：logistics.html
  

> http://www.cft.so/api/1/getOrderLogisticInfo.php?ak=Y2Z0X3dlY2hhdDA1&sn=09888KivnCiFCNGl5xB-TXQ7NisT-GHrj6TYvXCjUGSNZS3oWADFv-aLGUViCXTjlpGWsrk=
id=190985


```bash
{
    "status": 0,
    "message": "OK",
    "result": {
        "id": "190985",   //订单ID
        "cId": "1892",    //客户ID
        "pId": "6",   //品牌商
        "pName": "顺丰快递",  //品牌商名
        "osId": "4",    //流程ID
        "mailNo": "",   //物流单号
        "oTime": "1470123064",  //下单时间
        "dTime": "1470153600",  //预计送达日
        "fTime": "0",   //签收时间
        "track": [    //物流跟踪信息
            [
                {
                    "remark": "顺丰速运 已收取快件",   //节点信息
                    "accept_time": "2016-07-26 17:58:44", //时间
                    "accept_address": "深圳市",
                    "opcode": "50"
                },
                {
                    "remark": "快件派送不成功(因收方客户拒收快件),待进一步处理",
                    "accept_time": "2016-07-26 17:58:44",
                    "accept_address": "深圳市",
                    "opcode": "70"
                },
                {
                    "remark": "快件到达顺丰店/站 ",
                    "accept_time": "2016-07-26 17:58:44",
                    "accept_address": "深圳市",
                    "opcode": "130"
                },
                {
                    "remark": "正在派送途中,请您准备签收(派件人:刘爽,电话:687894897)",
                    "accept_time": "2016-07-26 17:58:44",
                    "accept_address": "深圳市",
                    "opcode": "44"
                },
                {
                    "remark": "快件正送往顺丰店/站 ",
                    "accept_time": "2016-07-26 17:58:44",
                    "accept_address": "深圳市",
                    "opcode": "123"
                }
            ]
        ]
    }
}
```