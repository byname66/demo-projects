# Port Scanner - Python 3 Version

This is a Python 3 conversion of a port scanning tool that was originally written in Python 2.

## Features

- Mass port scanning using masscan
- Service detection using nmap
- Web application title extraction
- Subdomain to IP resolution
- Multi-threaded scanning
- Result deduplication

## Requirements

- Python 3.6+
- masscan (external binary)
- nmap (external binary)

## Installation

1. Install Python dependencies:
```bash
pip install -r requirements.txt
```

2. Install masscan and nmap on your system

## Usage

```bash
python3 port_scanner_python3.py subdomain_file.txt
```

## Key Changes from Python 2 to Python 3

1. **Imports**: `Queue` → `queue`
2. **Print statements**: `print "text"` → `print("text")`
3. **Exception handling**: `except Exception, e` → `except Exception as e`
4. **String encoding**: Removed `reload(sys)` and `sys.setdefaultencoding('utf-8')`
5. **File operations**: Added explicit encoding parameters for text files
6. **String operations**: Updated regex patterns and string handling for Python 3
7. **Unicode handling**: Fixed Chinese character processing

## Output Files

- `result.txt`: Raw scan results
- `final_result.txt`: Deduplicated results
- `url.txt`: Extracted URLs
- `subdomain-ip.txt`: Subdomain to IP mappings
- `ip.txt`: Unique IP addresses