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
g_UVTWorkSpace = r"C:\Users\xiche\Desktop\UVT_WorkSpace"
g_ConfigFilePath = g_UVTWorkSpace + r"\ConfigFile\Pfs.Shared.GUI.App.Config.xml"
g_UVTDir = g_UVTWorkSpace + r"\UVTBuild19.4_Base\\"
g_UVTEXE = g_UVTDir + "\Pfs.Shared.GUI.App.exe"
g_ZipFileName = "UVTBuild19.4_Base"
g_ZipFileFullName = g_ZipFileName + ".zip"
g_ZipExtactDir = g_ZipFileName
g_BuildedZipFilePath = r"\\PFS-UVTSUPPORT\UVT Systems\Builds\\"+ g_ZipFileFullName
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