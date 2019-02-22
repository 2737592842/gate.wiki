# broker接口文档
<h2>获得可用的broker的IP及port接口</h2>
<h3>接口地址:http://address/getBroker</h3>
<h3>Method:GET</h3>
<h3>入参</h3>
<table>
<tr>
<td>参数</td>
<td>无</td>
<tr>
</table>
<h3>入参示例</h3>
<pre>
无
</pre>
<h3>出参字段</h3>
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>含义</td>
<td>备注</td>
</tr>
<tr>
<td>code</td>
<td>int</td>
<td>状态码</td>
<td>200获取成功 511获取失败</td>
</tr>
<tr>
<td>message</td>
<td>string</td>
<td>状态信息</td>
<td>
200对应的message
[getBroker success]
511对应的message
[sorry,there is no broker in redis]
[all brokers disabled...please wait]
[none of the broker is free...please wait]
</td>
</tr>
<tr>
<td>data</td>
<td>string</td>
<td>返回的数据</td>
<td>可用的broker的IP及port</td>
</tr>
</table>
<h3>出参示例</h3>
<pre>
{
    "code": 200,
    "message": "getBroker success",
    "data": "127.0.0.1:80"
}
</pre>
<h2>更新broker的连接数connected接口</h2>
<h3>接口地址:http://address/updateBroker</h3>
<h3>Method:POST</h3>
<h3>入参</h3>
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>含义</td>
<td>备注</td>
</tr>
<tr>
<td>ip</td>
<td>string</td>
<td>broker的ip及port</td>
<td>必传</td>
</tr>
<tr>
<td>type</td>
<td>string</td>
<td>
两种取值:
disconnected客户端断开与broker的连接
connected客户端连接broker
</td>
<td>必传</td>
</tr>
</table>
<h3>入参示例</h3>
<pre>
{
"ip":"127.0.0.1:80",
"type":"disconnected"
}
</pre>
<h3>出参字段</h3>
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>含义</td>
<td>备注</td>
</tr>
<tr>
<td>code</td>
<td>int</td>
<td>状态码</td>
<td>200g更新成功  400参数错误 511更新失败</td>
</tr>
<tr>
<td>message</td>
<td>string</td>
<td>状态信息</td>
<td>
200对应的message
[updateBroker success ++]
[updateBroker success --]
400对应的message
[type parameter error]
[ip parameter error,or the broker crashed,or the broker not idle, or the broker not connected]
511对应的message
[sorry,there is no broker in redis]
</td>
</tr>
<tr>
<td>data</td>
<td>string</td>
<td>不返回的数据</td>
<td>无</td>
</tr>
</table>
<h3>出参示例</h3>
<pre>
{
    "code": 200,
    "message": "updateBroker success --",
    "data": ""
}
</pre>