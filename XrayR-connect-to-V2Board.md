## 管理员用户登录v2b，进行如下配置：
1. 系统配置 -> 节点 -> 通讯密钥, 设置一个随机足够长的字符串作为通讯密钥
2. 服务器 -> 权限组管理，创建 一个权限管理组
3. 服务器 -> 节点管理，添加节点 VMess
<pre>
 节点名称：xxx
 节点标签：xxx
 节点地址：<XrayR节点的公网地址，域名或IP>
 权限组：<选择上一步设置的权限管理组>
 连接接端口：<5位的端口号, e.g. 12306>
 服务端口：<same as above>
 传输协议：<gRPC>
</pre>
4. 在节点管理列表页的 显隐 列，点击toggle button确保处于打开状态
5. 用户 -> 用户管理 -> 点击页面上方的 添加用户 图标 添加一个测试用户 
(如果没有用户，XrayR启动不了，报错users is null；且注意过期时间必须设置)


## 配置及启动XrayR
1. git clone https://github.com/XrayR-project/XrayR-release
2. cd XrayR-release
3. 编辑配置文件：config.yml (更改最基本设置如下):
<pre>
PanelType: "NewV2board"
ApiHost: <v2board的URL>
NodeID: <上面在V2Board中添加的节点的ID>
NodeType: V2ray
CertMode: none
</pre>
4. 启动docker：docker-compose up -d
5. 注意启动有无报错

## 在V2Board中，查看节点状态，此时应该显示 黄色的点

  