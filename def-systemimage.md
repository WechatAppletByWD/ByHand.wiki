# 数据库字段定义
### systemimage表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>id</td>
<td>int</td>
<td>10</td>
<td>主键id</td>
</tr>
<tr>
<td>pic</td>
<td>longblob</td>
<td>0</td>
<td>用户上传的任务图片的二进制存储</td>
</tr>
<tr>
<td>path</td>
<td>varchar</td>
<td>100</td>
<td>图片存储的绝对路径</td>
</tr>
<tr>
<td>upload_time</td>
<td>datetime</td>
<td>4</td>
<td>上传任务图片的时间</td>
</tr>
<tr>
<td>url</td>
<td>varchar</td>
<td>85</td>
<td>图片url</td>
</tr>
<tr>
<td>filename</td>
<td>varchar</td>
<td>45</td>
<td>图片名称</td>
</tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `systemimage` (
  `id` int(10) NOT NULL AUTO_INCREMENT,
  `pic` longblob NOT NULL,
  `path` varchar(100) COLLATE utf8_bin NOT NULL DEFAULT '',
  `upload_time` datetime(4) NOT NULL,
  `url` varchar(85) COLLATE utf8_bin NOT NULL DEFAULT '',
  `filename` varchar(45) COLLATE utf8_bin NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=161 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










