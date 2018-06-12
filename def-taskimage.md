# 数据库字段定义
### taskimage表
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
<td>username</td>
<td>varchar</td>
<td>20</td>
<td>用户昵称</td>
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
<tr>
<td>priority</td>
<td>tinyint</td>
<td>2</td>
<td>图片优先级(0普通图片 1需要长期存储的图片)</td>
</tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `taskimage` (
  `id` int(10) NOT NULL AUTO_INCREMENT,
  `pic` longblob NOT NULL,
  `path` varchar(100) COLLATE utf8_bin NOT NULL DEFAULT '',
  `upload_time` datetime(4) NOT NULL,
  `url` varchar(85) COLLATE utf8_bin NOT NULL DEFAULT '',
  `filename` varchar(45) COLLATE utf8_bin NOT NULL,
  `priority` tinyint(2) NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=327 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










