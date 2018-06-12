# 数据库字段定义
### suggestion表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>s_id</td>
<td>varchar</td>
<td>36</td>
<td>主键id</td>
</tr>
<tr>
<td>suggest_id</td>
<td>varchar</td>
<td>32</td>
<td>用户id</td>
</tr>
<tr>
<td>content</td>
<td>varchar</td>
<td>255</td>
<td>建议内容</td>
</tr>
<tr>
<td>create_time</td>
<td>datetime</td>
<td>4</td>
<td>发表建议时间</td>
</tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `suggestion` (
  `s_id` varchar(36) NOT NULL,
  `suggest_id` varchar(32) NOT NULL DEFAULT '',
  `content` varchar(255) DEFAULT '',
  `create_time` datetime(4) DEFAULT NULL,
  PRIMARY KEY (`s_id`),
  UNIQUE KEY `su_id` (`suggest_id`) USING BTREE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
</pre>










