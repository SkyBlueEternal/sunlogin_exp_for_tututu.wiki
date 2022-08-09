FAQ：如何让扫描变得更快？
```
请注意该方法可能会导致网络设备性能至瓶颈；在保证业务问题前提下使用。

修改如下文件中Line 64行的参数。
sunlogin_exp_for_tututu/sunlogin_exp_for_tututu.py
原文件：

nm.scan(hosts=ipmash, ports='40000-65535', arguments='--open -n -sS -T5')
修改后：

nm.scan(hosts=ipmash, ports='40000-65535', arguments='--open -n -sS -T5 --min-hostgroup 1024 --min-parallelism 10')
参考资料：

中文版：https://nmap.org/man/zh/man-performance.html
--min-hostgroup 1024：调整并行扫描组的大小，参考文章《详尽的Nmap扫描参数解析》
--min-parallelism 1024：调整探测报文的并行度
```
FAQ：如何修改Payload？
```
sunlogin_exp_for_tututu/blob/main/sunlogin_exp_for_tututu.py Line:25 & Line:53

Line:25 用于攻击的载荷。
Line:53 用于发现漏洞后展示的命令。
```