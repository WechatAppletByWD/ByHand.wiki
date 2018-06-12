# 数据库字段定义
### systemmessage表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>sm_id</td>
<td>varchar</td>
<td>36</td>
<td>主键id</td>
</tr>
<tr>
<td>receive_id</td>
<td>varchar</td>
<td>32</td>
<td>系统消息接收人id</td>
</tr>
<tr>
<td>toAll</td>
<td>tinyint</td>
<td>2</td>
<td>群发(0是 1否)</td>
</tr>
<td>topic</td>
<td>varchar</td>
<td>30</td>
<td>标题</td>
</tr>
<tr>
<td>content</td>
<td>varchar</td>
<td>60</td>
<td>内容</td>
</tr>
<tr>
<td>create_time</td>
<td>datetime</td>
<td>4</td>
<td>发布系统消息时间</td>
</tr>
<tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `systemmessage` (
  `sm_id` varchar(36) NOT NULL,
  `receive_id` varchar(32) DEFAULT '',
  `toAll` tinyint(2) DEFAULT '0',
  `topic` varchar(30) DEFAULT '',
  `content` varchar(60) DEFAULT NULL,
  `create_time` datetime(4) DEFAULT NULL,
  PRIMARY KEY (`sm_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
</pre>










