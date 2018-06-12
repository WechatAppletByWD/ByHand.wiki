# 数据库字段定义
### taskinfo表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>tlocation_id</td>
<td>varchar</td>
<td>36</td>
<td>主键id</td>
</tr>
<tr>
<td>title</td>
<td>varchar</td>
<td>100</td>
<td>任务标题</td>
</tr>
<tr>
<td>content</td>
<td>varchar</td>
<td>300</td>
<td>任务内容</td>
</tr>
<tr>
<td>status</td>
<td>tinyint</td>
<td>10</td>
<td>任务状态(-1失效 0发布 1接单 2撤销 3完成)</td>
</tr>
<tr>
<td>tcreate_time</td>
<td>datetime</td>
<td>4</td>
<td>任务发布时间</td>
</tr>
<tr>
<td>tend_time</td>
<td>datetime</td>
<td>4</td>
<td>任务结束时间</td>
</tr>
<tr>
<td>tcancel_time</td>
<td>datetime</td>
<td>4</td>
<td>任务撤销时间</td>
</tr>
<tr>
<td>tcreate_id</td>
<td>varchar</td>
<td>32</td>
<td>任务发布人id</td>
</tr>
<tr>
<td>tincept_id</td>
<td>varchar</td>
<td>32</td>
<td>任务接收人id</td>
</tr>
<tr>
<td>type</td>
<td>tinyint</td>
<td>5</td>
<td>任务类型</td>
</tr>
<tr>
<td>tavatarUrl</td>
<td>varchar</td>
<td>1000</td>
<td>用户上传图片url数组</td>
</tr>
<tr>
<td>reward</td>
<td>decimal</td>
<td>10</td>
<td>佣金</td>
</tr>
<tr>
<td>timeLimit</td>
<td>datetime</td>
<td>4</td>
<td>时限</td>
</tr>
<tr>
<td>msg</td>
<td>tinyint</td>
<td>2</td>
<td>0代表发布的任务 1代表接收的任务(参照用户id)</td>
</tr>
<tr>
<td>taddress</td>
<td>varchar</td>
<td>100</td>
<td>任务地址</td>
</tr>
<tr>
<td>avatarUrl</td>
<td>varchar</td>
<td>255</td>
<td>任务发布人头像url</td>
</tr>
<tr>
<td>tincept_time</td>
<td>datetime</td>
<td>4</td>
<td>任务接单时间</td>
</tr>
<tr>
<td>tachieve_time</td>
<td>datetime</td>
<td>4</td>
<td>任务完成时间</td>
</tr>
<tr>
<td>longitude</td>
<td>double</td>
<td>20</td>
<td>任务地址的经度</td>
</tr>
<tr>
<td>latitude</td>
<td>double</td>
<td>20</td>
<td>任务地址的纬度</td>
</tr>
<tr>
<td>distance</td>
<td>double</td>
<td>100</td>
<td>任务地址距离用户当前地址的距离</td>
</tr>
<tr>
<td>create_time</td>
<td>long</td>
<td>13</td>
<td>当前时间的时间戳</td>
</tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `taskinfo` (
  `tlocation_id` varchar(36) COLLATE utf8_bin NOT NULL DEFAULT '',
  `title` varchar(100) COLLATE utf8_bin DEFAULT '',
  `content` varchar(300) COLLATE utf8_bin DEFAULT '',
  `status` tinyint(10) DEFAULT '0',
  `tcreate_time` datetime(4) DEFAULT NULL,
  `tend_time` datetime(4) DEFAULT NULL,
  `tcancel_time` datetime(4) DEFAULT NULL,
  `tcreate_id` varchar(32) COLLATE utf8_bin DEFAULT '',
  `tincept_id` varchar(32) COLLATE utf8_bin DEFAULT '',
  `type` tinyint(5) DEFAULT '0',
  `tavatarUrl` varchar(1000) COLLATE utf8_bin DEFAULT '',
  `reward` decimal(10,5) DEFAULT '0.00000',
  `timeLimit` datetime(4) DEFAULT NULL,
  `msg` tinyint(2) DEFAULT '0',
  `taddress` varchar(100) COLLATE utf8_bin DEFAULT '',
  `avatarUrl` varchar(255) COLLATE utf8_bin DEFAULT '',
  `tincept_time` datetime(4) DEFAULT NULL,
  `tachieve_time` datetime(4) DEFAULT NULL,
  `longitude` double(20,10) DEFAULT '0.0000000000',
  `latitude` double(20,10) DEFAULT '0.0000000000',
  `distance` double(100,30) DEFAULT '0.000000000000000000000000000000',
  `create_time` bigint(13) DEFAULT '0',
  PRIMARY KEY (`tlocation_id`),
  KEY `in_status` (`status`) USING BTREE,
  KEY `in_tcreate_time` (`tcreate_time`) USING BTREE,
  KEY `in_tcreate_id` (`tcreate_id`) USING BTREE,
  KEY `in_type` (`type`) USING BTREE,
  KEY `in_tend_time` (`tend_time`) USING BTREE,
  CONSTRAINT `intcreate_id` FOREIGN KEY (`tcreate_id`) REFERENCES `userinfo` (`location_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










