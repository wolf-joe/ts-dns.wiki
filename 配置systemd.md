> 注：在ubuntu 18.04下测试成功

1. 在[release页](https://github.com/wolf-joe/ts-dns/releases)下载`ts-dns`的软件包并解压，如
   ```shell
   version="0.12.0"
   wget "https://github.com/wolf-joe/ts-dns/releases/download/v${version}/ts-dns_${version}_Linux_x86_64.tar.gz"
   mkdir "ts-dns/"
   tar xzvf "ts-dns_${version}_Linux_x86_64.tar.gz" -C"ts-dns/"
   ```

2. 将`ts-dns`可执行文件移动至`/usr/bin`目录，其它文件移动至`/etc/ts-dns/`目录，如
   ```shell
   sudo mv ./ts-dns/ts-dns /usr/bin/
   sudo mv ./ts-dns/ /etc/
   ```

3. 按需求编辑`ts-dns.toml`文件，如
   ```shell
   sudo vim /etc/ts-dns/ts-dns.toml
   ```

4. 生成`systemd`单元文件，如
   ```shell
   sudo vim /etc/systemd/system/ts-dns.service
   ```
   ```text
   [Unit]
   Description=Telescope DNS
   Documentation=https://github.com/wolf-joe/ts-dns
   After=network.target

   [Install]
   WantedBy=multi-user.target

   [Service]
   Type=simple
   User=root
   Restart=on-failure
   RestartSec=5s
   ExecStart=/usr/bin/ts-dns -c /etc/ts-dns/ts-dns.toml
   WorkingDirectory=/etc/ts-dns/
   ```

5. 应用`systemd`配置文件
   ```shell
   sudo systemctl daemon-reload
   ```

相关命令：

* 启动服务：`sudo systemctl start ts-dns`
* 停止服务：`sudo systemctl stop ts-dns`
* 重启服务：`sudo systemctl restart ts-dns`
* 查看状态：`sudo systemctl status ts-dns`
* 查看日志：`sudo journalctl -f -u ts-dns`