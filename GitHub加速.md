# 查询 IP 地址
通过 [查询 IP 地址](https://www.ipaddress.com/)，查询域名对应的 IP 地址。

# 修改 hosts

`hosts` 文件路径：`C:\Windows\System32\drivers\etc\hosts`

在 `hosts` 文件中增加网址域名与其对应的IP地址的关联数据：

```
140.82.114.4 github.com
140.82.113.3 gist.github.com
185.199.109.153 assets-cdn.github.com
140.82.113.10 codeload.github.com
199.232.68.133 raw.githubusercontent.com
199.232.69.194 github.global.ssl.fastly.net
```
> 不要简单的复制，在本机上查询域名对应的 IP 地址。

# 刷新本地 DNS
```shell
ipconfig /flushdns
```

