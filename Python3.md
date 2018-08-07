<!-- TOC -->
>
> - [Sort Lines in File](#sort-lines-in-file)
> - [Query value in Txt by Regex / Split](#query-value-in-txt-by-regex--split)
> - [Deploy UVT Test Environment](#deploy-uvt-test-environment)
> - [Get/Remove CSV Columns](#getremove-csv-columns)
> - [System Monitor](#system-monitor)
> - [Replace Json str by json lib](#replace-json-str-by-json-lib)
> - [Using python lib](#using-python-lib)
> - [create_cpu_ram_monitor_excel](#create_cpu_ram_monitor_excel)
> - [get process information](#get-process-information)

<!-- /TOC -->
### Sort Lines in File

```python
with open("in.txt") as f:
    content = f.readlines()
content = [x.strip().lower() for x in content]
content = [x for x in content if x]
content.sort()
outfile = open('out.txt', 'w')
for item in content:
    outfile.write("%s\n" % item)
```

### Query value in Txt by Regex / Split

```python
import sys
import re

inFile  = "in.txt"#sys.argv[1]
outFile = "out.txt"#sys.argv[2]
print(inFile + " -- " + outFile)
with open(inFile) as f:
    content1 = f.readlines()
# Get out key ~ value approximately
content1 = [x[11:21].strip() + "~"+ x[81:96] for x in content1 if x[11:21].strip()]
# Remove empty key string
content1 = [x for x in content1 if not (' ' in x.split("~")[0])]
# Remove special key string with _____ or -------
content1 = [re.sub('[\s+]', '',x) for x in content1 if not re.search('[_*-*]', x)]
# Remove value string witch is not number
content1 = [re.sub('[\s+]', '',x) for x in content1 if not re.search('[a-zA-Z_*-*]', x.split("~")[1])]
# Remove empty value string
content1 = [x for x in content1 if x.split("~")[1]]
# Split key and value with \t instead of ~
content1 = [x.replace("~", "\t") for x in content1]

thefile = open(outFile, 'w')
for item in content1:
thefile.write("%s \n" % item)
```

### Deploy UVT Test Environment

[DeployUVT.py](https://github.com/bearfly1990/PowerScript/blob/master/Python3/scripts/DeployUVT.py)
This process using the common operation of file and directory, also with the logging module

```python
import glob
import os
import shutil
import subprocess
import zipfile
import logging
g_UVTWorkSpace = r"C:\xxx\xxx\xxx\UxxxWorkSpace"
g_ConfigFilePath = g_UVTWorkSpace + r"\xxx\xxx.Config.xml"
g_UVTDir = g_UVTWorkSpace + r"\xxxBuildxxx_xxx\\"
g_UVTEXE = g_UVTDir + "\xxx.xxxxx.xxx.xxx.exe"
g_ZipFileName = "xxxBuildxxx_xxx"
g_ZipFileFullName = g_ZipFileName + ".zip"
g_ZipExtactDir = g_ZipFileName
g_BuildedZipFilePath = r"\\xxx\xxx\xxx\\"+ g_ZipFileFullName
def __main__():
    logging.basicConfig(filename='_DeployUVT.log', level=logging.INFO, format='%(asctime)s %(message)s')
    try:
        # print(os.path.isdir(g_UVTDir))
        if (os.path.exists(g_UVTDir)):
            shutil.rmtree(g_UVTDir)
            logging.info("Remove old Directory {0} succussfully".format(g_UVTDir))
        if(os.path.exists(g_ZipFileFullName)):
            os.remove(g_ZipFileFullName)
            logging.info("Remove old build zip {0} succussfully".format(g_ZipFileFullName))
        shutil.copy(g_BuildedZipFilePath, g_UVTWorkSpace)
        logging.info("Copy new build zip {0} succussfully".format(g_BuildedZipFilePath))
        zip_ref = zipfile.ZipFile(g_ZipFileFullName, 'r')
        zip_ref.extractall(g_ZipExtactDir)
        zip_ref.close()
        logging.info("Unzip new build zip to {0} succussfully".format(g_ZipExtactDir))
        shutil.copy(g_ConfigFilePath, g_UVTDir)
        logging.info('Copy config xml file:{0} succussfully'.format(g_ConfigFilePath))
        logging.info("run UVT exe...")
        subprocess.Popen([g_UVTEXE])
    except IOError as e:
        # print("Unable handle file. %s" % e)
        logging.error(e)
    except:
        # print("Unexpected error:", sys.exc_info())
        logging.error(e)
__main__()
```

### Get/Remove CSV Columns

[getExpectedColumns.py](https://github.com/bearfly1990/PowerScript/blob/master/Python3/scripts/csv/getExpectedColumns.py)

```python
import csv

file_expectedColumns = "getExpectedColumns.txt"
file_input = "getExpectedColumns_in.csv";
file_output= "getExpectedColumns_out.csv";

def del_cvs_col(fname, newfname, idxs, delimiter=','):
    with open(fname, 'r') as csvin, open(newfname, 'w', newline='') as csvout:
        reader = csv.reader(csvin, delimiter=delimiter)
        writer = csv.writer(csvout, delimiter=delimiter)
        rows = (tuple(item for idx, item in enumerate(row) if idx not in idxs) for row in reader)
        writer.writerows(rows)  

def removeNotMappedColumn(sourceCSVPath, targetCSVPath, expectedColumnsPath):
    csvFile = open(sourceCSVPath, "r")
    expectedColumns = []
    sourceColumns = []
    result = []

    with open(expectedColumnsPath) as f:
        expectedColumns = f.read().splitlines()

    reader = csv.reader(csvFile)
    for row in reader:
        sourceColumns = row
        break;

    for idx, item_csv in enumerate(sourceColumns):
        keyExist = False
        for item_key in expectedColumns:
            if(item_key.strip().upper() == item_csv.strip().upper()):
                keyExist = True
                break
        if not keyExist:
           result.append(idx)
    del_cvs_col(sourceCSVPath, targetCSVPath, result, ',')

removeNotMappedColumn(file_input, file_output, file_expectedColumns)
```

[removeCSVColumns.py](https://github.com/bearfly1990/PowerScript/blob/master/Python3/scripts/csv/removeCSVColumns.py)

```python
import csv

file_in = "removeColumns_in.csv"
file_out = "removeColumns_out.csv";
file_map = "removeColumns.txt"

def del_cvs_col(fname, newfname, idxs, delimiter=','):
    with open(fname, 'r') as csvin, open(newfname, 'w', newline='') as csvout:
        reader = csv.reader(csvin, delimiter=delimiter)
        writer = csv.writer(csvout, delimiter=delimiter)
        rows = (tuple(item for idx, item in enumerate(row) if idx not in idxs) for row in reader)
        writer.writerows(rows)  

def removeColumns(sourceCSVPath, targetCSVPath, columnsNeedRemovedPath):
    csvFile = open(sourceCSVPath, "r")
    columnsNeedRemoved = []
    sourceColumns = []
    result = []

    with open(columnsNeedRemovedPath) as f:
        columnsNeedRemoved = f.read().splitlines()

    reader = csv.reader(csvFile)
    for row in reader:
        sourceColumns = row
        break;

    for idx, item_csv in enumerate(sourceColumns):
        keyExist = False
        for item_key in columnsNeedRemoved:
            if(item_key.strip().upper() == item_csv.strip().upper()):
                keyExist = True
                break
        if keyExist:
           result.append(idx)
    del_cvs_col(sourceCSVPath, targetCSVPath, result, ',')

removeColumns(file_in, file_out, file_map)
```

### System Monitor

- [Demo](https://github.com/bearfly1990/PowerScript/tree/master/Python3/SystemMonitor)
- [LineChart](https://github.com/bearfly1990/PowerScript/blob/master/Python3/openpyxl/create_excel_linechart.py)

### Replace Json str by json lib

- [replaceJsonStr.py](https://github.com/bearfly1990/PowerScript/blob/master/Python3/json/replaceJsonStr.py)

### Using python lib

```python
import sys
sys.path.insert(0, r'\\nj.pfs.net\departments\Development\Team Engineering\xiche\pythonlib')
```

### create_cpu_ram_monitor_excel

[Demo](https://github.com/bearfly1990/PowerScript/blob/master/Python3/scripts/create_cpu_ram_monitor_excel.py)

### get process information

```python
import psutil
import csv
import re
import os
from subprocess import check_output
import subprocess
try:
    # a = subprocess.check_output("tasklist  /FI \"imagename eq java.exe\"",shell=True,stderr=subprocess.STDOUT)
    # print(a.decode("utf-8").split("\r\n"))
    # print(str(a).split("\r\n"))
    pass
except subprocess.CalledProcessError as e:
    raise RuntimeError("command '{}' return with error (code {}): {}".format(e.cmd, e.returncode, e.output))

tasks = csv.DictReader(subprocess.check_output("tasklist /fo csv").splitlines())
# print(tasks)
def get_processes_running():
    tasks = subprocess.check_output("tasklist  /FI \"imagename eq java.exe\" /FI \"username eq system\"").decode("utf-8").split("\r\n")
    p = []
    for task in tasks:
        m = re.match("(.+?) +(\d+) (.+?) +(\d+) +(\d+.* K).*",task)
        if m is not None:
            p.append({"image":m.group(1),
                        "pid":m.group(2),
                        "session_name":m.group(3),
                        "session_num":m.group(4),
                        "mem_usage":m.group(5)
                        })
    return p

processes = get_processes_running()

for process in processes:
    # print(process["pid"], process["mem_usage"])
    ps = psutil.Process(int(process["pid"]))  
    print(ps.cpu_percent(interval=1.0))

def processinfo(processName):
    pids = psutil.pids()
    pids_return = []
    for pid in pids:
        p = psutil.Process(pid)
        if processName.lower() in p.name().lower() :
            pids_return.append(pid)
    return pids_return

for pid in processinfo("code.exe"):
    ps = psutil.Process(pid)  
    print(ps.cpu_percent(interval=1.0), ps.memory_percent())
```
