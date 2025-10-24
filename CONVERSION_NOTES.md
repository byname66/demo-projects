# Python 2 到 Python 3 转换说明

## 转换完成的文件
- **原文件**: 用户提供的Python 2代码
- **新文件**: `port_scanner.py` (Python 3版本)

## 主要变更清单

### 1. Shebang行
```diff
- #!/usr/bin/python
+ #!/usr/bin/python3
```

### 2. 模块导入
```diff
- import Queue
+ import queue
```

### 3. 移除Python 2特有的编码设置
```diff
- reload(sys)
- sys.setdefaultencoding('utf-8')
```
**原因**: Python 3默认使用UTF-8编码，不需要这些设置

### 4. Print语句改为函数
```diff
- print '[*] 主机 ' + scan_ip + ' 的 ' + str(port) + ' 端口服务为：' + service_name
+ print('[*] 主机 ' + scan_ip + ' 的 ' + str(port) + ' 端口服务为：' + service_name)

- print e
+ print(e)

- print "Usage: python "+sys.argv[0]+u" 子域名文件"
+ print("Usage: python " + sys.argv[0] + " 子域名文件")
```

### 5. 异常处理语法
```diff
- except Exception, e:
+ except Exception as e:
```

### 6. 文件操作模式
```diff
- with open('result.txt', 'ab+') as f:
+ with open('result.txt', 'a+') as f:
```
**原因**: 在Python 3中，字符串操作应使用文本模式，二进制模式仅用于字节操作

### 7. 字符串编码/解码处理

**Title函数的重大改进**:
```python
# Python 2 版本
response = re.findall(u'<title>(.*?)</title>', r.content, re.S)
res = response[0].decode(actual_encode).decode('utf-8').encode('utf-8')

# Python 3 版本
try:
    content = r.content.decode(actual_encode if actual_encode else 'utf-8')
except:
    try:
        content = r.content.decode('utf-8')
    except:
        content = r.content.decode('latin-1')

response = re.findall(r'<title>(.*?)</title>', content, re.S)
res = response[0]  # Python 3中字符串已经是Unicode
```

**改进点**:
- 添加了编码错误处理的fallback机制
- 移除了重复的encode/decode操作
- Python 3中字符串默认就是Unicode，无需额外转换

### 8. 变量命名优化
```diff
def Multithreading():
-   queue = Queue.Queue()
+   q = queue.Queue()
```
**原因**: 避免变量名与导入的模块名冲突

### 9. Headers访问安全性
```diff
- banner = r.headers['server']
+ banner = r.headers.get('server', 'Unknown')
```
**原因**: 使用get方法避免KeyError，提高健壮性

## 功能保留验证

✅ **所有原有功能均已保留**:
1. 子域名IP解析 (`Get_domain_ip`)
2. Masscan端口扫描 (`Masportscan`)
3. Nmap服务识别 (`Nmapscan`)
4. 网站标题获取 (`Title`)
5. 结果去重 (`Removedup`)
6. 多线程扫描 (`Multithreading`)
7. 命令行参数处理
8. 执行时间统计

✅ **逻辑流程完全一致**:
1. 检查ip.txt是否存在
2. 不存在则解析子域名获取IP
3. 使用masscan扫描端口
4. 使用nmap识别服务
5. HTTP服务获取网站标题
6. 结果写入文件并去重
7. 生成最终结果文件

✅ **输入输出保持不变**:
- **输入**: 子域名列表文件
- **输出**: 
  - `subdomain-ip.txt`
  - `ip.txt`
  - `masscan.json`
  - `final_result.txt`
  - `url.txt`

## 兼容性测试

✅ **语法检查**: 通过 `python3 -m py_compile` 验证
✅ **导入检查**: 所有导入语句符合Python 3规范
✅ **文件操作**: 文本和二进制模式正确使用
✅ **字符串处理**: Unicode处理符合Python 3标准

## 安装和运行

### 安装依赖
```bash
pip3 install -r requirements.txt
```

### 运行脚本
```bash
sudo python3 port_scanner.py subdomains.txt
```

## 注意事项

1. **权限要求**: 需要root权限运行masscan和nmap
2. **外部依赖**: 需要安装masscan (路径: `../masscan/bin/masscan`)
3. **Python版本**: 需要Python 3.6或更高版本
4. **线程数**: 默认200线程，可根据系统性能调整

## 测试建议

1. 准备测试用的子域名文件
2. 确保masscan和nmap已安装
3. 使用小范围数据进行初步测试
4. 验证所有输出文件格式正确
5. 检查中文字符显示正常
