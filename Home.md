##通用接口格式

接口格式文档一般有两部分内容，第一部分为字段的类型解释，第二部分为示例
接口采用json串传输，处了通用接口

字段内容：

| 字段  |     名称      | 类型 | 示例 | 说明 |
| ------------- |:-------------:| :-----:|:-----:|:-----:|
| code      		| 请求返回的状态码 | 整形|200|200一般是成功，失败是400
| message      |状态信息      | 字符串   |success|失败了会给出一些<br>错误的信息，用于错误记录
| cost_time      | 接口从收到到返回花费的时间      |   毫秒 |300|
| data | 返回数据      |   json数组|｛"time"：1231231｝|具体的数据

示例：
```js
{
    "code":200,
    "message":"success",
    "cost_time":"3000"
    "data":
    [
        {"firstName":"Brett","lastName":"McLaughlin","email":"aaaa"},
        {"firstName":"Jason","lastName":"Hunter","email":"bbbb"},
        {"firstName":"Elliotte","lastName":"Harold","email":"cccc"}
    ]
}
```






##验证手机号接口

data数组内容

| 字段  |     名称      | 类型 | 示例
| ------------- |:-------------:| -----:|-----:|
|       | right-aligned | $1600 ||
| col 2 is      | centered      |   $12 ||
| zebra stripes | are neat      |    $1 ||

