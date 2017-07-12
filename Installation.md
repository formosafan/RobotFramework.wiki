Robot Framework為一款自動化測試框架，結合python並使用keyword driven script透過不同事情所引用之Library，使用Keyword套出想要的結果。

## Robot_Framework環境安裝
### 所需工具
* Sublime Text 3
* Python
* Robot Framework
* Robot Framework-Selenium 2 Library
* PhantomJS
* Chrome WebDriver
### 建議使用文字編輯器 Sublime Text 3
* [Sublime Text 3 下載](https://www.sublimetext.com/)
* [套件管理工具Package Control 下載](https://packagecontrol.io/)
* [Package Control安裝方式說明](https://packagecontrol.io/installation)，找到 Installation > Simple，照說明安裝：
  1. Click the Preferences > Browse Packages… menu
  2. Browse up a folder and then into the Installed Packages/ folder
  3. Download Package Control.sublime-package and copy it into the Installed Packages/ directory
  4. Restart Sublime Text
* 安裝Robot Framework Assistant : 
  1. 點選 Sublime Text 3 > Preferences > Package Control
  2. 輸入 Install Package
  3. 輸入 robot framework assistant
  4. 按 enter
* 設定編輯器語法格式 : 
  1. Restart Sublime Text
  2. 點選 Sublime Text 3 > View>Syntax > Rebot Framework Syntax Highlighting
### Python & 自動化框架 Robot Framework & 其他 Library 安裝
更詳細步驟可參考此頁面 [連結](https://github.com/robotframework/robotframework/blob/master/INSTALL.rst)，或直接參考下列步驟：
* [Python2下載](https://www.python.org/downloads/) 
  1. 執行安裝python-2.7.12.msi，在Customize Python 2.7.12 的地方把 Add python.exe to Path 選擇安裝到 local drive
  2. 假如安裝時有照上述選擇 Add python.exe to Path 的話，這段設定環境變數步驟可忽略，設定Path : 熱鍵 Win+Pause > 找到Path設定<InstallationDir>;<ScriptsDir>在Path環境變數的一開始 (e.g. C:\Python27)
  3. Jython installation(目前沒裝，有需要的人再自行安裝)
  4. IronPython installation(目前沒裝，有需要的人再自行安裝)
  5. 安裝Robot Framework : 假如沒有多版本的python的話，直接進入<ScriptsDir>，CMD輸入指令pip install robotframework(進入D:\Python27\Scripts)
  6. Pip安裝Selenium 2 Library : cmd指令pip install robotframework-selenium2library
  7. Pip驗證方式 : cmd指令pip list，會找到robot framework和robot framework-selenium2library
  8. Pip安裝Robot framework request library : pip install -U requests & pip install -U robotframework-requests
  9. Pip安裝docx2txt：pip install docx2txt
  10. 設定PYTHONPATH環境變數 : { PYTHON_INSTALLATION_PATH }/Lib/site-packages/Selenium2Library
### Headless Webkit - PhantomJS
* [PhantomJS 下載](http://phantomjs.org/)
* 解壓縮到自訂路徑，例如 : D:\phantomjs-2.1.1-windows
* 設定Path環境變數 : 將 D:\phantomjs-2.1.1-windows
* 驗證安裝 : cmd下輸入phantomjs (進入D:\phantomjs-2.1.1-windows\bin\)
### Chrome WebDriver
* 下載 [Chrome WebDriver](https://sites.google.com/a/chromium.org/chromedriver/downloads)
* 將執行檔放在Python根目錄，例如: C:\Python27