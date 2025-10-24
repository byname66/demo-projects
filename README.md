# Port Scanner - Python 3 Version

这是一个端口扫描工具的Python 3版本，用于扫描子域名对应的IP地址并识别开放的端口和服务。

## 功能特性

- 子域名IP解析
- 使用masscan进行快速端口扫描
- 使用nmap进行服务识别
- 自动识别HTTP/HTTPS服务并获取网站标题
- 多线程扫描支持
- 结果自动去重

## 依赖要求

### 系统依赖
- Python 3.6+
- masscan (需要安装在 `../masscan/bin/masscan` 路径)
- nmap

### Python依赖
```bash
pip install -r requirements.txt
```

## 使用方法

```bash
python3 port_scanner.py <子域名文件>
```

### 参数说明
- `<子域名文件>`: 包含子域名列表的文本文件，每行一个子域名

## 输出文件

- `subdomain-ip.txt`: 子域名和对应IP的映射
- `ip.txt`: 去重后的IP列表
- `masscan.json`: masscan扫描结果（JSON格式）
- `result.txt`: 临时扫描结果
- `final_result.txt`: 最终扫描结果
- `url.txt`: 提取的网站URL列表

## Python 2 到 Python 3 的主要变更

1. **导入模块**: `Queue` → `queue`
2. **print语句**: 添加括号 `print()` 
3. **异常处理**: `except Exception, e:` → `except Exception as e:`
4. **文件操作**: 二进制模式 `'ab+'` → 文本模式 `'a+'`
5. **字符串编码**: 移除不必要的 encode/decode 操作，Python 3默认使用Unicode
6. **移除**: `reload(sys)` 和 `sys.setdefaultencoding('utf-8')`

## 注意事项

- 需要root权限运行（masscan和nmap需要）
- 默认线程数为200，可根据需要调整
- 扫描速率设置为1000包/秒，可根据网络情况调整
- 超过50个开放端口的主机会被视为可能存在防火墙误报

## 示例

```bash
# 创建子域名文件
echo "www.example.com" > subdomains.txt
echo "mail.example.com" >> subdomains.txt

# 运行扫描
sudo python3 port_scanner.py subdomains.txt
```
