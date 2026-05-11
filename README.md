# VPS安装MySQL教程：Ubuntu怎么装？CentOS怎么装？root密码忘了怎么办？远程连接死活连不上怎么排查？（附丽萨主机套餐选购建议）

朋友前段时间买了台VPS想跑一个小项目，装MySQL卡了三个小时找我救场——一会儿依赖报错，一会儿远程连不上，一会儿密码不知道改哪里。说实话，整套流程其实不难，但坑确实不少，而且网上的教程要么年份太老，要么写到一半就断掉了。

这篇把 VPS 安装 MySQL 教程从头到尾理一遍：Ubuntu 和 CentOS 各给一套可以直接跑的命令，安全初始化不跳过，远程连接三步走一起说清楚。

---

**MySQL 是什么：** MySQL 是目前用得最广的开源关系型数据库，VPS 上安装 MySQL 的核心流程是：用系统包管理器拉取安装包 → 启动服务 → 跑安全初始化脚本 → 按需开放远程访问。一台全新 VPS 从零开始，照着步骤走，15 分钟以内能搞定。

---

## 装 MySQL 之前先确认这几件事

系统版本方面，Ubuntu 22.04 LTS 或 CentOS Stream 9 都行。**推荐 Ubuntu 22.04 LTS**——apt 源里的 MySQL 版本维护比较积极，依赖问题少，新手不容易卡。CentOS 7 已经停更，能不用就不用。

VPS 规格的底线：

- 内存 1GB 以上（MySQL 8.x 轻载状态下常驻内存 400-600MB）
- 硬盘 20GB SSD 起步
- 开放 SSH 端口（22），以及后续需要的 3306 端口

如果你还没有 VPS，丽萨主机有美国 CN2 GIA、香港、新加坡、台湾等线路，国内访问延迟低，入门款月付 ¥35，装一套完整的数据库服务器绰绰够用。👉 [查看丽萨主机当前所有套餐与价格](https://lisahost.com/aff.php?aff=1587)

---

## Ubuntu 上的 VPS 安装 MySQL 教程（8.x 版本）

**第 1 步：更新系统包**

bash
sudo apt-get update && sudo apt-get upgrade -y


别跳这步。依赖版本没对齐，后面报错的概率会高很多。

**第 2 步：安装 MySQL Server**

bash
sudo apt-get install -y mysql-server


安装过程中某些版本会弹出紫色配置界面问你要不要设密码，没出现就跳过——后面 `mysql_secure_installation` 里会统一处理。

**第 3 步：启动并设置开机自启**

bash
sudo systemctl start mysql
sudo systemctl enable mysql


**第 4 步：验证服务状态**

bash
sudo systemctl status mysql


看到 `Active: active (running)` 那行就说明跑起来了。

**第 5 步：跑安全初始化脚本**

bash
sudo mysql_secure_installation


这步不要省。它会帮你做完几件必要的事：设置 root 密码（或强化现有密码）、删除匿名用户、禁用 root 远程登录、删除测试库。每个选项都选 Y，密码复杂度视你的需求选中等或高即可。

---

## CentOS 上的 VPS 安装 MySQL 教程

CentOS 官方源默认装的是 MariaDB，不是 MySQL，所以要先加 MySQL 官方 Yum 源，这是 CentOS 新手第一个容易绕进去的弯。

**第 1 步：添加 MySQL 官方源**

CentOS 7：
bash
sudo rpm -Uvh https://repo.mysql.com/mysql84-community-release-el7-1.noarch.rpm
sudo yum install -y mysql-server


CentOS 8 / Stream：
bash
sudo rpm -Uvh https://repo.mysql.com/mysql84-community-release-el8-1.noarch.rpm
sudo dnf install -y mysql-server


**第 2 步：启动服务**

bash
sudo systemctl start mysqld
sudo systemctl enable mysqld


注意：CentOS 上服务名是 `mysqld`，不是 `mysql`。这个细节很多人踩——特别是 `systemctl status` 查状态的时候写错服务名，以为服务没跑起来，其实只是名字写错了。

**第 3 步：拿临时密码**

bash
sudo grep 'temporary password' /var/log/mysqld.log


MySQL 在 CentOS 上首次启动会自动生成一个临时密码写进日志，上面这行命令把它挖出来。

**第 4 步：登录并立刻改密码**

bash
mysql -uroot -p


输入刚才找到的临时密码。进去之后立刻改，不改的话连建库都做不了：

sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '你的新密码';


密码要求：大小写字母 + 数字 + 特殊字符。MySQL 8 默认密码验证策略比较严，不符合规则直接拒掉，报错信息不明显，新手容易以为是别的问题。

**第 5 步：安全初始化**

bash
sudo mysql_secure_installation


和 Ubuntu 一样，照做就行。

---

## 远程连接配置：三件事缺一不可

VPS 安装 MySQL 之后，远程连不上是最高频的问题。三件事要全做到位，少了哪个都不行。

**第一：建一个允许远程登录的专用用户**

不要拿 root 开远程，安全风险太高。单独建一个：

sql
CREATE USER '用户名'@'%' IDENTIFIED BY '密码';
GRANT ALL PRIVILEGES ON *.* TO '用户名'@'%';
FLUSH PRIVILEGES;


`'%'` 是允许从任意 IP 登录的意思。如果你的来源 IP 固定，把 `%` 换成具体 IP，安全性更好。

**第二：修改 MySQL 绑定地址**

Ubuntu 配置文件在 `/etc/mysql/mysql.conf.d/mysqld.cnf`，CentOS 在 `/etc/my.cnf`，找到 `bind-address` 这行改成：


bind-address = 0.0.0.0


改完重启服务：

bash
sudo systemctl restart mysql    # Ubuntu
sudo systemctl restart mysqld   # CentOS


**第三：防火墙开放 3306 端口**

Ubuntu（ufw）：
bash
sudo ufw allow 3306/tcp
sudo ufw reload


CentOS（firewalld）：
bash
sudo firewall-cmd --permanent --add-port=3306/tcp
sudo firewall-cmd --reload


用的是云厂商 VPS 的话，还要在控制面板安全组里加 3306 入站规则。丽萨主机的 VPS 可以通过工单系统处理，客服响应速度不错，没遇到过拖很久的情况。

---

## root 密码忘了怎么办

这事儿真会发生，写一下。

Ubuntu 上比较省事，因为 root 默认用的是 unix socket 认证，直接 `sudo mysql` 就能进去：

bash
sudo mysql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '新密码';
FLUSH PRIVILEGES;


CentOS 上麻烦一点，要停掉 mysqld 服务、加 `--skip-grant-tables` 参数重启，进去改完再改回正常模式。搜 `mysqld skip-grant-tables 重置密码` 有很多完整教程，这里不展开。

---

## 丽萨主机 VPS 套餐对比

装 MySQL 对 VPS 的硬件要求不高，真正影响体验的是**线路质量**——SSH 连接卡顿的话，跑个长查询都难受。特别是国内访问，CN2 GIA 这类精品线路比普通线路延迟低一大截。

下面是丽萨主机几条主流线路的方案，价格均为官网公开信息：

| 线路/方案 | CPU | 内存 | 硬盘 | 流量/带宽 | 参考月付 | 购买 |
|-----------|-----|------|------|-----------|----------|------|
| 美国 CN2 GIA 试用版 | 1核 | 1GB | 10GB SSD | 1GB | ¥2（1天） |  [先试用再决定](https://lisahost.com/aff.php?aff=1587) |
| 美国 CN2 GIA 基础版 | 1核 | 1GB | 20GB SSD | 500GB | ¥35 |  [选择此方案](https://lisahost.com/aff.php?aff=1587) |
| 新加坡原生 IP VPS | 1核 | 1GB | 20GB SSD | 按套餐 | ¥25起 |  [查看最新价格](https://lisahost.com/aff.php?aff=1587) |
| 台湾原生 IP VPS | 1核 | 1GB | 20GB SSD | 按套餐 | ¥43起 |  [查看最新价格](https://lisahost.com/aff.php?aff=1587) |
| 香港 CMI 精品线路 | 1核 | 1GB+ | 20GB+ SSD | 按套餐 | ¥89起 |  [选择此方案](https://lisahost.com/aff.php?aff=1587) |
| 美国 AS9929 线路 | 1核+ | 1GB+ | SSD | 按套餐 | 年付179起 |  [查看最新价格](https://lisahost.com/aff.php?aff=1587) |

跑 MySQL 用来测试或者小项目的话，CN2 GIA 基础版 ¥35/月完全够用。不确定线路适不适合，可以先用 ¥2 的一天试用版测一下 SSH 连接质量和延迟，再决定要哪个方案。

48 小时内不满意可以全额退款，试错成本基本可以忽略。

👉 [对比丽萨主机全部套餐，选最适合你的方案](https://lisahost.com/aff.php?aff=1587)

---

## 装完之后建议做的几件事

不是必须，但做了后面会省很多麻烦：

1. **定期备份数据库**：`mysqldump -u root -p 数据库名 > backup_$(date +%Y%m%d).sql`，哪怕每天手动跑一次也比什么都不做强
2. **禁用 root 远程登录**：`mysql_secure_installation` 里选了 Y 就行，没选的现在补上
3. **按最小权限授权**：不同项目建不同用户，只授需要的库的权限，别动不动全给 `ALL PRIVILEGES ON *.*`
4. **3306 不用时别乱开**：公网暴露 MySQL 端口是被扫描的高频目标，只在需要时开，或者用 SSH 隧道转发

---

## 常见问题

**Q：VPS 内存只有 512MB，能装 MySQL 吗？**

A：勉强能跑，但 MySQL 8.x 轻载也吃 400MB+，小内存机器建议调 `my.cnf` 里的 `innodb_buffer_pool_size`，或者改装 MariaDB，内存占用低一档。

**Q：Ubuntu 和 CentOS 哪个更适合跑 MySQL？**

A：两个都行，推荐 Ubuntu 22.04 LTS。apt 源版本跟进快，遇到问题的教程和社区资料也更多。CentOS 7 已停更，别再用了。

**Q：远程连接一直报 "Can't connect to MySQL server on host"，怎么查？**

A：按顺序查四步：① MySQL 服务有没有在跑——`systemctl status mysqld`；② 3306 端口有没有监听——`netstat -tlnp | grep 3306`；③ 防火墙有没有放行；④ 云控制台安全组有没有加规则。90% 的连不上问题出在这四步里面。

**Q：安装 MySQL 后 VPS 内存快满了，怎么优化？**

A：编辑 `/etc/mysql/my.cnf`，加上或修改：`innodb_buffer_pool_size = 128M`（小内存机器），重启服务，内存压力明显下降。

**Q：丽萨主机的 VPS 支持完整安装 MySQL 吗？**

A：支持，系统镜像选 Ubuntu 或 CentOS 后有完整 root 权限，装什么环境都没限制。

---

## 最后说一句

VPS 安装 MySQL 教程这个事儿，说复杂不复杂，但有几个点不到位就会一直卡：CentOS 上要手动加官方源、安全初始化脚本不跑是隐患、远程连接三步缺一不可。按上面的顺序走完，一般 15 分钟搞定。

VPS 方面，线路选对了 SSH 操作顺畅很多，装环境的体验差别挺大的。丽萨主机有 ¥2 的试用套餐，先跑一天看看网络质量再决定要哪个长期方案，不亏。

👉 [立即查看丽萨主机最新套餐与优惠](https://lisahost.com/aff.php?aff=1587)
