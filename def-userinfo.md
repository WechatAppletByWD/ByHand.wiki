# 数据库字段定义
### userinfo表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>location_id</td>
<td>varchar</td>
<td>32</td>
<td>主键id</td>
</tr>
<tr>
<td>username</td>
<td>varchar</td>
<td>20</td>
<td>用户昵称</td>
</tr>
<tr>
<td>password</td>
<td>varchar</td>
<td>20</td>
<td>密码</td>
</tr>
<tr>
<td>sex</td>
<td>tinyint</td>
<td>3</td>
<td>性别(0未知 1男 2女)</td>
</tr>
<tr>
<td>wechat</td>
<td>varchar</td>
<td>40</td>
<td>微信号</td>
</tr>
<tr>
<td>qq</td>
<td>varchar</td>
<td>20</td>
<td>qq号</td>
</tr>
<tr>
<td>tel</td>
<td>varchar</td>
<td>20</td>
<td>手机号</td>
</tr>
<tr>
<td>address</td>
<td>varchar</td>
<td>100</td>
<td>用户地址</td>
</tr>
<tr>
<td>ip</td>
<td>varchar</td>
<td>128</td>
<td>用户登录设备ip地址</td>
</tr>
<tr>
<td>device</td>
<td>varchar</td>
<td>40</td>
<td>用户使用的设备型号</td>
</tr>
<tr>
<td>credit</td>
<td>int</td>
<td>11</td>
<td>用户积分</td>
</tr>
<tr>
<td>rank</td>
<td>tinyint</td>
<td>5</td>
<td>用户等级(1大众会员 2黄金会员 3铂金会员 4钻石会员) </td>
</tr>
<tr>
<td>create_time</td>
<td>datetime</td>
<td>4</td>
<td>用户注册时间</td>
</tr>
<tr>
<td>avatarUrl</td>
<td>varchar</td>
<td>255</td>
<td>用户头像url</td>
</tr>
<tr>
<td>last_address</td>
<td>varchar</td>
<td>100</td>
<td>用户上一次发布任务的地址</td>
</tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `userinfo` (
  `location_id` varchar(32) COLLATE utf8_bin NOT NULL,
  `username` varchar(20) COLLATE utf8_bin DEFAULT '',
  `password` varchar(20) COLLATE utf8_bin DEFAULT '',
  `sex` tinyint(3) DEFAULT '0',
  `wechat` varchar(40) COLLATE utf8_bin DEFAULT '',
  `qq` varchar(20) COLLATE utf8_bin DEFAULT '',
  `tel` varchar(20) COLLATE utf8_bin DEFAULT '',
  `address` varchar(100) COLLATE utf8_bin DEFAULT '',
  `ip` varchar(128) COLLATE utf8_bin DEFAULT '',
  `device` varchar(40) COLLATE utf8_bin DEFAULT '',
  `credit` int(11) DEFAULT '0',
  `rank` tinyint(5) DEFAULT '0',
  `create_time` datetime(4) DEFAULT NULL,
  `avatarUrl` varchar(255) COLLATE utf8_bin DEFAULT '',
  `last_address` varchar(100) COLLATE utf8_bin DEFAULT '',
  PRIMARY KEY (`location_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










