### Ignore WIKI. It is for an older version of this script. Needs updating.

## Welcome to the simpchin_detect wiki!

**Instructions**:
1. There are two options to run this script:
    * simpchin_detect.py, which can be run in command line. This will require a python installation, along with zhon, os, re, and docs2txt libraries.
    * simpchin_detect.exe (placed in the dist folder), which can be run by double-clicking the .exe. The .exe is standalone; it contains a python installation and all dependencies. 
 2. Place the .py or .exe in the folder containing the .docx documents that need to be checked.
 3. Run the script. This will create a results.txt file. Here are the possible results:
    * _The file is not .docx_<br/>
       results.txt will contain the message<br/> "{document} is not a docx file".<br/> Nothing else will happen.
    * _The file does not contain Chinese text_<br/>
       results.txt will contain the message<br/> "{document} does not contain Chinese text".<br/> Nothing else will happen.
    * _The file contains only Traditional Chinese characters_<br/>
       results.txt will contain the message<br/> "PASSED {document} is written in Traditional Chinese".<br/> Nothing else will happen.
    * _The file contains only Simplified Chinese characters_<br/>
       results.txt will contain the message<br/> "ERROR {document} is written in Simplified Chinese".<br/> Nothing else will happen.
    * _The file contains both variants of Chinese, i.e. contains Traditional Chinese characters but also characters contained in ONLY the Simplified Chinese set._<br/>
       results.txt will contain the message<br/> "ERROR {document} has both Simplified and Traditional characters.<br/>output_{document}.txt has been generated. It is a list of Simplified characters to be fixed."<br/> Use output_{document}.txt as a reference to correct {document}.
      