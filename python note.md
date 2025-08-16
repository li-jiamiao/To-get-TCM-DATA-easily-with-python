创建一个虚拟环境

​

 make a project in IDEA

在虚拟环境下安装selenium

 WIN+R--CMD--

```txt
C:\Users\L>D:\my_python\newday\.venv\Scripts\activate
(.venv) C:\Users\L>python --version
#Python 3.13.2
(.venv) C:\Users\L>pip install selenium
#TO SLOW--USE A MIRROR
#CTRL+C--EIXT
(.venv) C:\Users\L>pip install selenium -i https://pypi.tuna.tsinghua.edu.cn/simple
[notice] To update, run: python.exe -m pip install --upgrade pip
#cmd-path is wrong
#(.venv) C:\Users\L>python.exe -m pip install --upgrade pip
#Traceback (most recent call last):
#  File "<frozen runpy>", line 189, in _run_module_as_main
# File "<frozen runpy>", line 148, in _get_module_details
#  File "<frozen runpy>", line 112, in _get_module_details
#  File "D:\my_python\newday\.venv\Lib\site-packages\pip\__init__.py", line 1, in <module>
#    from typing import List, Optional
#  File "D:\develop\py311\Lib\typing.py", line 29, in <module>
#    import re as stdlib_re  # Avoid confusion with the re we export.
#  File "D:\develop\py311\Lib\re\__init__.py", line 125, in <module>
#    from . import _compiler, _parser
#  File "D:\develop\py311\Lib\re\_compiler.py", line 18, in <module>
#    assert _sre.MAGIC == MAGIC, "SRE module mismatch"
#AssertionError: SRE module mismatch
##set a path
(.venv) C:\Users\L>echo %PATH%
#D:\my_python\newday\.venv\Scripts;D:\develop\py312\Scripts;D:\develop\py312\DLLs;D:\develop\py312\Scripts\;D:\develop\py312\;D:\2021-1\生科大实验\qpcr\bin;C:\Users\L\AppData\Local\Microsoft\WindowsApps;C:\Users\L\AppData\Roaming\npm;C:\Program Files\Bandizip\;D:\develop\IntelliJ IDEA 2024.3.3\bin;;

(.venv) C:\Users\L>set PATH=D:\develop\py312\;%PATH%
(.venv) C:\Users\L> python.exe -m pip install --upgrade pip
(.venv) C:\Users\L>pip install pandas -i https://pypi.tuna.tsinghua.edu.cn/simple
#also can download a .whl file which is ralated in advance
#pip install D:\my_python\newday\pandas-2.2.3-cp311-cp311-win_amd64.whl

#deactivate--exit the .venv

```

不知道为什么还是没有安装selenium到虚拟环境，再次安装（可能是没有安装到他想要的位置）

```txt
D:\my_python\re\.venv\Scripts\python.exe -m pip install selenium
```

成功后再次升级pip，运行下方代码成功

```txt
from selenium import webdriver
from selenium.webdriver.edge.service import Service

# 指定 msedgedriver.exe 的路径
edge_driver_path = r'D:\my_python\re\edgedriver_win64\msedgedriver.exe'

# 创建 WebDriver 实例
service = Service(edge_driver_path)
driver = webdriver.Edge(service=service)

# 打开网页
driver.get("https://www.jianshu.com/p/746e105a29e4")

# 关闭浏览器
driver.quit()
```

我想要运行的全部代码如下

```txt
from pathlib import Path

# 定义目录路径
dir_path = Path('table')

# 检查目录是否存在，如果不存在则创建
if not dir_path.exists():
    dir_path.mkdir(parents=True, exist_ok=True)
    print("目录 'table' 已创建")
else:
    print("目录 'table' 已存在")
#运行成功后用ctrl+、注释掉代码

    import time
import pandas as pd
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

# 配置浏览器驱动路径
chrome_driver_path = 'D:\my_python\newday\edgedriver_win64\msedgedriver.exe'  # 替换为你的chromedriver路径
service = Service(executable_path=chrome_driver_path)

# 中药列表
goods = ["Rehmanniae Radix Praeparata", "Cortex Moutan", "Cuscutae Semen", "Paeoniae Radix Alba"]

# 创建数据保存目录
import os
if not os.path.exists('table'):
    os.makedirs('table')

# 定义函数：爬取数据并保存
def scrape_tcm_data(good):
    try:
        # 启动浏览器
        driver = webdriver.Chrome(service=service)
        driver.maximize_window()
        driver.get('https://old.tcmsp-e.com/tcmsp.php')  # TCMSP网站地址

        # 输入中药名称并搜索
        input_element = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.XPATH, '//*[@id="inputVarTcm"]'))
        input_element.send_keys(good, Keys.ENTER)
        time.sleep(2)  # 等待页面加载

        # 点击进入化合物信息页面
        compound_link = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.XPATH, '//*[@id="grid"]/div[2]/table/tbody/tr/td[3]/a'))
        )
        compound_link.click()
        time.sleep(2)

        # 获取化合物和靶点信息
        data = driver.page_source
        df1 = pd.read_html(data)[0]  # 获取化合物信息表格
        df2 = pd.read_html(data)[1]  # 获取靶点信息表格

        # 保存数据到CSV文件
        df1.to_csv(f'table/mol_{good}.csv', index=False)
        df2.to_csv(f'table/mol_target_{good}.csv', index=False)

    except Exception as e:
        print(f"爬取 {good} 时出错: {e}")
    finally:
        driver.quit()  # 关闭浏览器

# 遍历中药列表，爬取数据
for good in goods:
    print(f"正在爬取: {good}")
    scrape_tcm_data(good)
    print(f"完成爬取: {good}")

print("所有数据爬取完成！")
```

一个小技能——使用快捷键注释

1. **选中代码**：用鼠标或键盘选择你不需要再运行的代码块。
2. **快捷键注释**：

    - **Windows/Linux**：按 `Ctrl + /`（正斜杠）。
    - **Mac**：按 `Command + /`。

这个快捷键会将选中的代码块添加注释符号（`#`）。如果再次按下相同的快捷键，代码会被取消注释。

你的代码看起来是一个用于从TCMSP（中药系统药理学数据库）网站爬取中药化合物及其靶点信息的Python脚本。以下是对代码的分析和一些建议：

### 代码功能分析：

1. **目录创建**：

    - 代码会检查是否存在一个名为`table`的目录，如果不存在则创建。这个目录用于保存爬取的数据。
2. **中药列表**：

    - 定义了一个中药名称列表`goods`，包含四种中药：`Rehmanniae Radix Praeparata`、`Cortex Moutan`、`Cuscutae Semen`、`Paeoniae Radix Alba`。
3. **爬取函数****`scrape_tcm_data`**：

    - 使用Selenium启动浏览器，访问TCMSP网站。
    - 输入中药名称并搜索。
    - 点击进入化合物信息页面。
    - 使用`pandas`的`read_html`方法从页面中提取表格数据（化合物信息和靶点信息）。
    - 将提取的数据保存为CSV文件。
4. **异常处理**：

    - 如果在爬取过程中发生错误，会打印错误信息并继续尝试爬取下一个中药。
5. **浏览器关闭**：

    - 在每次爬取完成后，关闭浏览器。

### 代码改进建议：

1. **浏览器驱动路径问题**：

    - 你使用的是Edge浏览器驱动（`msedgedriver.exe`），但代码中使用的是`webdriver.Chrome`。需要将`webdriver.Chrome`改为`webdriver.Edge`，以匹配浏览器驱动。

修改代码：
Python复制driver = webdriver.Edge(service=service)

1. **等待页面加载**：

    - 你使用了`time.sleep()`来等待页面加载，这可能不够高效。建议使用Selenium的`WebDriverWait`和`expected_conditions`来等待特定元素加载完成。

示例：
Python复制WebDriverWait(driver, 10).until(     EC.presence\_of\_element\_located((By.XPATH, '你的目标元素XPath')) )

1. **数据提取**：

    - 使用`pd.read_html`提取表格数据时，需要确保页面中确实存在表格。如果页面结构发生变化，可能会导致错误。建议在提取表格之前检查页面源码是否包含表格。

示例：
Python复制tables = pd.read\_html(data) if len(tables) >= 2:     df1 = tables[0]     df2 = tables[1] else:     print(f"页面中未找到足够的表格数据: {good}")     return

1. **文件名问题**：

    - 中药名称可能包含特殊字符或空格，直接用作文件名可能会导致问题。建议对文件名进行清理或替换特殊字符。

示例：
Python复制safe\_name = good.replace(" ", "\_").replace("/", "\_") df1.to\_csv(f'table/mol\_{safe\_name}.csv', index=False) df2.to\_csv(f'table/mol\_target\_{safe\_name}.csv', index=False)

1. **异常处理**：

    - 在`try-except`块中，建议记录更详细的错误信息，例如堆栈跟踪，以便于调试。

示例：
Python复制import traceback try:     # 爬取逻辑 except Exception as e:     print(f"爬取 {good} 时出错: {e}")     traceback.print\_exc()

1. **代码优化**：

    - 如果需要频繁访问TCMSP网站，建议考虑使用API（如果提供）或其他更高效的方法，而不是每次都启动浏览器。

### 修改后的代码片段：

以下是部分修改后的代码示例：

Python复制

```javascript
from selenium import webdriver
from selenium.webdriver.edge.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import pandas as pd
import os
import traceback

# 浏览器驱动路径
edge_driver_path = 'D:\\my_python\\re\\edgedriver_win64\\msedgedriver.exe'
service = Service(executable_path=edge_driver_path)

# 中药列表
goods = ["Rehmanniae Radix Praeparata", "Cortex Moutan", "Cuscutae Semen", "Paeoniae Radix Alba"]

# 创建数据保存目录
if not os.path.exists('table'):
    os.makedirs('table')

# 定义爬取函数
def scrape_tcm_data(good):
    try:
        driver = webdriver.Edge(service=service)
        driver.maximize_window()
        driver.get('https://old.tcmsp-e.com/tcmsp.php')

        # 输入中药名称并搜索
        input_element = WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.XPATH, '//*[@id="inputVarTcm"]'))
        )
        input_element.send_keys(good, Keys.ENTER)

        # 等待页面加载并点击化合物链接
        WebDriverWait(driver, 10).until(
            EC.presence_of_element_located((By.XPATH, '//*[@id="grid"]/div[2]/table/tbody/tr/td[3]/a'))
        ).click()

        # 获取页面数据
        data = driver.page_source
        tables = pd.read_html(data)
        if len(tables) >= 2:
            df1 = tables[0]
            df2 = tables[1]
            # 清理文件名
            safe_name = good.replace(" ", "_").replace("/", "_")
            df1.to_csv(f'table/mol_{safe_name}.csv', index=False)
            df2.to_csv(f'table/mol_target_{safe_name}.csv', index=False)
        else:
            print(f"页面中未找到足够的表格数据: {good}")
    except Exception as e:
        print(f"爬取 {good} 时出错: {e}")
        traceback.print_exc()
    finally:
        driver.quit()

# 遍历中药列表并爬取数据
for good in goods:
    print(f"正在爬取: {good}")
    scrape_tcm_data(good)
    print(f"完成爬取: {good}")

print("所有数据爬取完成！")
```

### 注意事项：

1. **TCMSP网站的使用条款**：

    - 在爬取数据时，请确保遵守TCMSP的使用条款。TCMSP是一个用于研究目的的数据库，其内容不应用于紧急医疗或专业建议。
2. **网站结构变化**：

    - 如果TCMSP网站的页面结构发生变化，可能需要更新XPath或其他定位方法。
3. **性能优化**：

    - 如果需要爬取大量数据，建议优化代码以提高效率，例如使用并发或异步请求。

希望这些建议对你有帮助！

```txt
import os
import pandas as pd
from selenium import webdriver
from selenium.webdriver.edge.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import traceback

# 浏览器驱动路径
edge_driver_path = 'D:\\my_python\\re\\edgedriver_win64\\msedgedriver.exe'
service = Service(executable_path=edge_driver_path)

# 化合物列表
compounds = ["Benzoic acid"]

# 创建数据保存目录
if not os.path.exists('table'):
    os.makedirs('table')

# 定义爬取函数
def scrape_compound_data(compound):
    try:
        driver = webdriver.Edge(service=service)
        driver.maximize_window()
        driver.get('https://old.tcmsp-e.com/tcmsp.php')

        # 等待下拉菜单按钮加载完成
        dropdown_button = WebDriverWait(driver, 30).until(
            EC.element_to_be_clickable((By.CSS_SELECTOR, 'button.btn.dropdown-toggle'))
        )
        dropdown_button.click()  # 点击下拉菜单按钮

        # 等待下拉菜单完全展开
        WebDriverWait(driver, 30).until(
            EC.visibility_of_element_located((By.CSS_SELECTOR, 'ul.dropdown-menu'))
        )

        # 定位下拉菜单并选择最匹配的 "Chemical name"
        select_element = driver.find_element(By.ID, "searchItemTcm")
        select = Select(select_element)
        # 选择最匹配的选项
        matching_option = None
        for option in select.options:
            if "Chemical name" in option.text:
                if not matching_option or option.text.startswith(compound):
                    matching_option = option
                    break
        if matching_option:
            select.select_by_visible_text(matching_option.text)
        else:
            print("No matching 'Chemical name' option found.")

        # 等待输入框加载完成
        input_element = WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.ID, "inputVarTcm"))
        )

        # 输入化合物名称并搜索
        input_element.send_keys(compound, Keys.ENTER)

        # 等待页面加载并点击靶点链接
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.XPATH, '//*[@id="grid"]/div[2]/table/tbody/tr/td[3]/a'))
        ).click()

        # 获取页面数据
        data = driver.page_source
        df1 = pd.read_html(data)[0]  # 获取化合物信息表格
        df2 = pd.read_html(data)[1]  # 获取靶点信息表格

        # 保存数据到CSV文件
        df1.to_csv(f'table/mol_{compound}.csv', index=False)
        df2.to_csv(f'table/mol_target_{compound}.csv', index=False)

    except Exception as e:
        print(f"爬取 {compound} 时出错: {e}")
        traceback.print_exc()
        driver.save_screenshot("error.png")  # 保存错误截图
    finally:
        driver.quit()

# 遍历化合物列表并爬取数据
for compound in compounds:
    print(f"正在爬取: {compound}")
    scrape_compound_data(compound)
    print(f"完成爬取: {compound}")

print("所有数据爬取完成！")
```

点击高亮条目

```javascript
         # 等待搜索结果加载并找到第一条高亮的条目
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.CSS_SELECTOR, "tr[k-alt='0']"))
        )
        first_highlighted_row = driver.find_element(By.CSS_SELECTOR, "tr[k-alt='0']")

        # 点击该条目以进入详细信息页面
        first_highlighted_row.click()

        # 等待详细信息页面加载并获取 "related targets" 表格
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.ID, "kendo_target"))
        )
        targets_table = driver.find_element(By.ID, "kendo_target")
        df_targets = pd.read_html(targets_table)

        # 保存数据到CSV文件
        df_targets.to_csv(f'table/related_targets_{compound}.csv', index=False)

    except Exception as e:
        print(f"爬取 {compound} 时出错: {e}")
        traceback.print_exc()
        driver.save_screenshot("error.png")  # 保存错误截图
    finally:
        driver.quit()

# 遍历化合物列表并爬取数据
for compound in compounds:
    print(f"正在爬取: {compound}")
    scrape_compound_data(compound)
    print(f"完成爬取: {compound}")

print("所有数据爬取完成！")
```

新修改的代码

```txt
import os
import pandas as pd
from selenium import webdriver
from selenium.webdriver.edge.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import traceback

# 浏览器驱动路径
edge_driver_path = 'D:\\my_python\\re\\edgedriver_win64\\msedgedriver.exe'
service = Service(executable_path=edge_driver_path)

# 化合物列表
compounds = ["Benzoic acid"]

# 创建数据保存目录
if not os.path.exists('table'):
    os.makedirs('table')

# 定义爬取函数
def scrape_compound_data(compound):
    try:
        driver = webdriver.Edge(service=service)
        driver.maximize_window()
        driver.get('https://old.tcmsp-e.com/tcmsp.php')

        # 等待下拉菜单按钮加载完成
        dropdown_button = WebDriverWait(driver, 30).until(
            EC.element_to_be_clickable((By.CSS_SELECTOR, 'button.btn.dropdown-toggle'))
        )
        dropdown_button.click()  # 点击下拉菜单按钮

        # 等待下拉菜单完全展开
        WebDriverWait(driver, 30).until(
            EC.visibility_of_element_located((By.CSS_SELECTOR, 'ul.dropdown-menu'))
        )

        # 等待下拉菜单选项加载完成
        WebDriverWait(driver, 30).until(
            EC.presence_of_all_elements_located((By.CSS_SELECTOR, 'ul.dropdown-menu li'))
        )

        # 使用JavaScript点击下拉菜单选项
        script = "document.querySelector('select[name=qs]').value='molecule_name';"
        driver.execute_script(script)

        # 等待输入框加载完成
        input_element = WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.ID, "inputVarTcm"))
        )

        # 输入化合物名称并搜索
        input_element.send_keys(compound)
        search_button = driver.find_element(By.ID, "searchBtTcm")
        search_button.click()

        # 等待搜索结果加载并找到第一条高亮的条目
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.CSS_SELECTOR, "tr[k-alt='0']"))
        )
        first_highlighted_row = driver.find_element(By.CSS_SELECTOR, "tr[k-alt='0']")

        # 点击该条目以进入详细信息页面
        first_highlighted_row.click()

        # 等待详细信息页面加载并获取 "related targets" 表格
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.ID, "kendo_target"))
        )
        targets_table = driver.find_element(By.ID, "kendo_target")
        df_targets = pd.read_html(targets_table)

        # 保存数据到CSV文件
        df_targets.to_csv(f'table/related_targets_{compound}.csv', index=False)

    except Exception as e:
        print(f"爬取 {compound} 时出错: {e}")
        traceback.print_exc()
        driver.save_screenshot("error.png")  # 保存错误截图
    finally:
        driver.quit()

# 遍历化合物列表并爬取数据
for compound in compounds:
    print(f"正在爬取: {compound}")
    scrape_compound_data(compound)
    print(f"完成爬取: {compound}")

print("所有数据爬取完成！")
```

20250225成功拿下基础版

```txt
import os
import time
import pandas as pd
from selenium import webdriver
from selenium.webdriver.edge.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import traceback

# 浏览器驱动路径
edge_driver_path = 'D:\\my_python\\re\\edgedriver_win64\\msedgedriver.exe'
service = Service(executable_path=edge_driver_path)

# 化合物列表
compounds = ["Ferulic acid"]

# 创建数据保存目录
if not os.path.exists('table'):
    os.makedirs('table')

# 定义爬取函数
def scrape_compound_data(compound):
    try:
        driver = webdriver.Edge(service=service)
        driver.maximize_window()
        driver.get('https://www.tcmsp-e.com/tcmsp.php')

        # 等待下拉菜单按钮加载完成并点击
        dropdown_button = WebDriverWait(driver, 30).until(
            EC.element_to_be_clickable((By.CSS_SELECTOR, 'button.btn.dropdown-toggle'))
        )
        dropdown_button.click()

        # 等待下拉菜单完全展开
        WebDriverWait(driver, 30).until(
            EC.visibility_of_element_located((By.CSS_SELECTOR, 'ul.dropdown-menu'))
        )

        # 使用JavaScript设置下拉菜单选项为 "molecule_name"
        script = "document.querySelector('select[name=qs]').value='molecule_name';"
        driver.execute_script(script)

        # 等待输入框加载完成并输入化合物名称
        input_element = WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.ID, "inputVarTcm"))
        )
        input_element.send_keys(compound)

        # 点击搜索按钮
        search_button = driver.find_element(By.ID, "searchBtTcm")
        search_button.click()

        # 等待搜索结果加载并点击第一条高亮的条目
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.CLASS_NAME, "highlight"))
        )
        first_highlighted_row = driver.find_element(By.CLASS_NAME, "highlight")
        first_highlighted_row.click()

        # 等待详细信息页面加载并获取 "related targets" 表格
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.ID, "kendo_target"))
        )
        div = driver.find_element(By.ID, "kendo_target")
        #div2 = div.find_element(By.TAG, "div")
        #div20 = div.find_element(By.TAG, "div")
        #?还不对等一下
        # v2 = div.find_element(By.XPATH, ".//div[contains(@class, 'k-pager-wrap') and contains(@class, 'k-grid-pager')]")
        #         # 获取总页数获取总页数
        #last_page_link = div20.find_element(By.TAG, "//a[@title='Go to the last page']")
        last_page_link = div.find_element(By.CSS_SELECTOR, "a[title='Go to the last page']")
        total_pages = int(last_page_link.get_attribute("data-page"))
        print(f"Total pages: {total_pages}")

        # 初始化数据列表
        data = []

        # 遍历每一页
        for page in range(1, total_pages + 1):
            # 等待表格加载完成
            WebDriverWait(driver, 30).until(
                EC.presence_of_element_located((By.ID, "kendo_target"))
            )
            div3 = driver.find_element(By.ID, "kendo_target")
            div4 = div3.find_element(By.CLASS_NAME, "k-grid-content")
            table = div4.find_element(By.TAG_NAME, "table")

            # 提取表格数据
            rows = table.find_elements(By.TAG_NAME, "tr")
            for row in rows:
                cols = row.find_elements(By.TAG_NAME, "td")
                if cols:  # 确保行中有单元格
                    data.append([col.text for col in cols])

            # 如果不是最后一页，点击下一页按钮
            if page < total_pages:
                #next_page_button = div2.find_element(By.XPATH, "//a[@class='k-link' and @title='Go to the next page']")
                next_page_button = div3.find_element(By.CSS_SELECTOR, "a[title='Go to the next page']")

                next_page_button.click()
                time.sleep(2)  # 等待页面加载

        # 使用Pandas创建DataFrame并保存到CSV
        df = pd.DataFrame(data)
        df.to_csv(f'table/related_targets_{compound}.csv', index=False, encoding='utf-8-sig')
        print(f"Data for {compound} has been saved to CSV.")

    except Exception as e:
        print(f"爬取 {compound} 时出错: {e}")
        traceback.print_exc()
        driver.save_screenshot("error.png")  # 保存错误截图
    finally:
        driver.quit()

# 遍历化合物列表并爬取数据
for compound in compounds:
    print(f"正在爬取: {compound}")
    scrape_compound_data(compound)
    print(f"完成爬取: {compound}")

print("所有数据爬取完成！")
```

​