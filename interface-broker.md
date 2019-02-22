# broker接口文档
<h2>获得可用的broker接口</h2>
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
<td>200成功 400失败</td>
</tr>
<tr>
<td>message</td>
<td>string</td>
<td>状态信息</td>
<td>无</td>
</tr>
<tr>
<td>data</td>
<td>jsonObject</td>
<td>返回的数据</td>
<td>无</td>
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