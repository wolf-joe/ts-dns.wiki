UPDATE：`v0.14.0`之后的`ts-dns`可以将`no_cookie`选项设置为`true`来禁用EDNS COOKIE。设置后`ts-dns`可以正常从`119.29.29.29`获取DNS响应。

---
经测试，在向DNSPOD公共DNS（`119.29.29.29`）发送解析请求时，如请求中携带EDNS COOKIE信息，则大概率会出现`i/o timeout`或`connection refused`等错误。所以在`ts-dns`支持禁用EDNS COOKIE之前，不建议将`119.29.29.29`设为`ts-dns`的上游DNS服务器。
测试过程如下：
```shell
➜  ~ dig @119.29.29.29 ip.cn                

; <<>> DiG 9.11.3-1ubuntu1.11-Ubuntu <<>> @119.29.29.29 ip.cn
; (1 server found)
;; global options: +cmd
;; connection timed out; no servers could be reached
➜  ~
➜  ~ dig @119.29.29.29 ip.cn +subnet=1.2.4.8

; <<>> DiG 9.11.3-1ubuntu1.11-Ubuntu <<>> @119.29.29.29 ip.cn +subnet=1.2.4.8
; (1 server found)
;; global options: +cmd
;; connection timed out; no servers could be reached
➜  ~
➜  ~ dig @119.29.29.29 ip.cn +nocookie      

; <<>> DiG 9.11.3-1ubuntu1.11-Ubuntu <<>> @119.29.29.29 ip.cn +nocookie
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 35154
;; flags: qr rd ra; QUERY: 1, ANSWER: 3, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;ip.cn.				IN	A

;; ANSWER SECTION:
ip.cn.			529	IN	A	198.41.214.99
ip.cn.			529	IN	A	104.16.24.99
ip.cn.			529	IN	A	104.16.25.99

;; Query time: 9 msec
;; SERVER: 119.29.29.29#53(119.29.29.29)
;; WHEN: Mon Apr 20 17:38:09 CST 2020
;; MSG SIZE  rcvd: 82
```