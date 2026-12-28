# Linux 常用命令

> 本文档整理第 2 次实验中使用与练习过的 Linux 常用命令，按功能分类，每条给出作用与示例。

## 一、目录与文件查看

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `pwd` | 显示当前所在目录的绝对路径 | `pwd` |
| `ls` | 列出目录内容 | `ls -l`（详细信息）、`ls -a`（含隐藏文件）、`ls -lh`（易读大小） |
| `cd` | 切换目录 | `cd /home`、`cd ..`（上一级）、`cd ~`（家目录） |
| `tree` | 以树形结构显示目录 | `tree -L 2` |

## 二、目录与文件操作

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `mkdir` | 创建目录 | `mkdir test`、`mkdir -p a/b/c`（递归创建） |
| `rmdir` | 删除空目录 | `rmdir test` |
| `touch` | 创建空文件或更新时间戳 | `touch hello.py` |
| `cp` | 复制文件或目录 | `cp a.txt b.txt`、`cp -r dir1 dir2` |
| `mv` | 移动或重命名 | `mv a.txt b.txt`、`mv a.txt /tmp/` |
| `rm` | 删除文件或目录 | `rm a.txt`、`rm -r dir`、`rm -rf dir`（强制，慎用） |
| `ln` | 创建链接 | `ln -s /path/target link`（软链接） |

## 三、文件内容查看

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `cat` | 一次性输出文件全部内容 | `cat a.txt` |
| `less` | 分页查看，可上下翻页 | `less a.txt` |
| `head` | 查看文件开头 | `head -n 10 a.txt` |
| `tail` | 查看文件末尾 | `tail -n 20 a.txt`、`tail -f log.txt`（实时跟踪） |
| `wc` | 统计行数、单词数、字节数 | `wc -l a.txt` |

## 四、查找与文本处理

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `find` | 按名字、类型、时间查找文件 | `find . -name "*.py"` |
| `grep` | 在文件中搜索关键字 | `grep -n "main" a.c`、`grep -r "TODO" .` |
| `sort` | 排序 | `sort a.txt` |
| `uniq` | 去重（常与 sort 搭配） | `sort a.txt \| uniq` |
| `sed` | 按行替换或编辑文本 | `sed 's/old/new/g' a.txt` |
| `awk` | 按列处理文本 | `awk '{print $1}' a.txt` |

## 五、权限与用户

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `chmod` | 修改文件权限 | `chmod 755 run.sh`、`chmod +x run.sh` |
| `chown` | 修改文件所有者 | `sudo chown user:user a.txt` |
| `whoami` | 查看当前用户 | `whoami` |
| `sudo` | 以管理员权限执行 | `sudo apt update` |
| `passwd` | 修改密码 | `passwd` |

## 六、系统与进程

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `ps` | 查看进程 | `ps aux`、`ps -ef` |
| `top` | 实时查看资源占用 | `top` |
| `kill` | 结束进程 | `kill -9 PID` |
| `df` | 查看磁盘空间 | `df -h` |
| `du` | 查看目录占用大小 | `du -sh .` |
| `free` | 查看内存使用 | `free -h` |
| `uname` | 查看系统信息 | `uname -a` |
| `date` | 显示或设置日期时间 | `date` |
| `history` | 查看历史命令 | `history \| tail` |
| `clear` | 清屏 | `clear` |

## 七、软件安装与压缩

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `apt` | Debian/Ubuntu 安装软件包 | `sudo apt install git` |
| `yum` | CentOS 安装软件包 | `sudo yum install git` |
| `tar` | 打包或解包 | `tar -czf a.tar.gz dir`、`tar -xzf a.tar.gz` |
| `zip` / `unzip` | 压缩与解压 zip | `zip -r a.zip dir`、`unzip a.zip` |

## 八、网络与远程

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `ping` | 测试网络连通性 | `ping -c 4 baidu.com` |
| `ip` | 查看或配置网络 | `ip addr` |
| `ssh` | 远程登录 | `ssh user@192.168.1.10` |
| `scp` | 远程复制文件 | `scp a.txt user@host:/tmp/` |
| `wget` / `curl` | 下载文件或访问接口 | `wget https://example.com/a.zip` |

## 九、帮助

| 命令 | 作用 | 示例 |
| --- | --- | --- |
| `man` | 查看命令手册 | `man ls` |
| `--help` | 查看简要帮助 | `ls --help` |
| `which` | 查询命令所在路径 | `which python3` |

---

> 说明：命令行中的 `|` 表示管道，把前一个命令的输出交给后一个命令处理，例如 `ps aux | grep python`。
