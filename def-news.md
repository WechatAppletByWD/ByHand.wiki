# 数据库字段定义
### news表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>news_id</td>
<td>varchar</td>
<td>36</td>
<td>主键id</td>
</tr>
<tr>
<td>title</td>
<td>varchar</td>
<td>40</td>
<td>新闻标题</td>
</tr>
<tr>
<td>content</td>
<td>longtext</td>
<td>0</td>
<td>新闻内容</td>
</tr>
<tr>
<td>upload_time</td>
<td>datetime</td>
<td>4</td>
<td>新闻发布时间</td>
</tr>
<tr>
<td>school</td>
<td>varchar</td>
<td>40</td>
<td>发布院校</td>
</tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `news` (
  `news_id` varchar(36) NOT NULL,
  `title` varchar(40) DEFAULT '',
  `content` longtext,
  `upload_time` datetime(4) DEFAULT NULL,
  `school` varchar(40) DEFAULT '',
  PRIMARY KEY (`news_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
</pre>










