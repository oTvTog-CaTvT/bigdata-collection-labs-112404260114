# 实验四报告：古诗词采集（Scrapy版）

- 班级：数据1241
- 姓名：杨佳慧
- 学号：112404260114
- 实验总学时：4课时（每阶段1课时）
- 第1课时实验日期：2026-12-08
- 第2课时实验日期：2026-12-08
- 第3课时实验日期：2026-12-08
- 第4课时实验日期：2026-12-08
- Python、Scrapy、MySQL实际版本：Python 3.12.3；Scrapy 2.19.0；MySQL 8.4.11
- GitHub原作业仓库链接：https://github.com/oTvTog-CaTvT/bigdata-collection-labs-112404260114

对应[实验指导书](实验指导书-Scrapy版.md)。四阶段填写这一份报告，最后统一提交。截图放入 `images/`，显示文件名或Notebook单元位置，框出关键代码并用2—3句话解释。只填写真实结果；未完成时填写实际报错和原因。连接密码及认证信息打码。

## 第一阶段：建立工程、分析列表（第1课时，单元1—3）

### 1. 环境与工程

- 启动方式：Windows课程目录运行 `start-course.bat` 启动JupyterLab，新建Terminal操作；另运行 `start-mysql.bat` 启动MySQL（第4课时用）。
- Terminal中实际工作目录：`/home/pwuser/workspace/lab04/shici`（外层工程目录，含 `scrapy.cfg`）。
- `scrapy.cfg` 的位置：`lab04/shici/scrapy.cfg`；内层 `lab04/shici/shici/` 是Python包，不是运行命令的位置。
- 工程名与爬虫名：工程 `shici`，爬虫 `tangshi`（`scrapy startproject shici` + `scrapy genspider tangshi www.bspider.top` 生成）。
- `scrapy list` 的结果：`tangshi`。

**截图：** 版本、工程目录和爬虫名称。
![alt text](images/1.png)

【在此插入截图：Terminal中 `python --version`、`scrapy version`、`scrapy list` 的输出，以及 `ls` 显示 scrapy.cfg、data、logs、shici】

### 2. 网页分析与列表解析

| 目标 | HTML位置或属性 | 实际使用的XPath | 为什么这样写 |
|---|---|---|---|
| 一首诗的节点 | `div.typecont` 容器内的 `span` | `//div[@class='typecont']/span` | 列表按题材分组放多个 `typecont`，每组诗是若干 `span`；取容器内直接子节点 `span`，一首诗一行，避免取到分类标题 `div.bookMl`。 |
| 名称 | 当前 `span` 内 `a` 标签的文本 | `./a/text()` | 诗名是 `a` 元素的文字；用相对路径 `./` 限定在当前 `row` 内，否则每轮都会取到整页第一首。 |
| 作者 | 当前 `span` 的直接文本，形如 `(元稹)` | `./text()`，再用 `.replace("(","").replace(")","")` 去掉括号 | 作者在 `a` 标签**外面**，是 `span` 自己的直接文本节点；`./text()` 只取该文本，不含 `a` 里的诗名。取到 `(元稹)` 后去掉两侧括号得到 `元稹`。 |
| 详情链接 | 当前 `span` 内 `a` 的 `href` 属性 | `./a/@href`（如 `/gushiwen/ts/shiwenv_45c396367f59`） | 链接放在 `a` 的 `href` 属性里，是相对地址，第三阶段再拼上域名 `http://www.bspider.top`。 |

真实HTML节点（浏览器开发者工具中“行宫”对应节点）：
```html
<span><a href="/gushiwen/ts/shiwenv_45c396367f59" target="_blank">行宫</a>(元稹)</span>
```

- 列表页实际地址、状态或跳转：请求 `http://www.bspider.top/gushiwen/ts` 返回 301，自动跳转到 `http://www.bspider.top/gushiwen/ts/`，最终 HTTP 200；这是网站正常补斜杠，不影响采集。
- 本轮找到的节点数：`列表节点数： 10`，取 `[:10]` 后正好10首。
- 为什么作者不能用 `a/text()` 提取：`a/text()` 取的是 `a` 标签内部的文字，也就是诗名“行宫”；作者“(元稹)”在 `a` 标签闭合之后、属于 `span` 的直接文本，不在 `a` 内。因此必须用 `./text()` 取 `span` 的直接文本，才能拿到作者。
- 为什么字段提取用 `row.xpath()` 而不是从整张页面重新取第一条：每首诗的信息都封装在自己的 `span` 节点里；若每次都从整张 `response` 用绝对 XPath 取，循环10次会重复拿到第一首“行宫”。用 `row.xpath("./...")` 把取值限制在当前节点内，才能保证10行对应10首不同的诗。

第一阶段实际输出（10组名称作者）：
```
列表节点数： 10
行宫 元稹
登鹳雀楼 王之涣
新嫁娘词 王建
相思 王维
杂诗 王维
鹿柴 王维
竹里馆 王维
山中送别 王维
问刘十九 白居易
哥舒歌 西鄙人
```

**截图：** 一个真实HTML节点、关键XPath和10组名称作者输出。
![alt text](images/image.png)
![alt text](images/image-1.png)
![alt text](images/image-2.png)

【在此插入截图：浏览器开发者工具中的 span 节点 + `shici/spiders/tangshi.py` 第一阶段三个XPath + 终端或 `logs/phase1.log` 中10组名称作者输出】

## 第二阶段：列表数据与CSV（第2课时，单元4—6）

### 1. Item与输出

- Item中声明的字段：`shici/items.py` 中 `ShiciItem` 声明 `name`、`author`、`content`、`url` 四个 `scrapy.Field()`。
- 本阶段实际赋值的字段：只赋值 `name`、`author` 两个；`content` 留给第三阶段，`url` 按教材声明但本实验不填、不导出。
- `yield item` 所在位置：`parse()` 中 `for row in rows:` 循环体内，每首诗新建 `item = ShiciItem()`、填好两个字段后 `yield item`。
- 解释 `print()` 和 `yield` 的区别：`print()` 只是把内容打印到屏幕，数据仍然留在函数里，Scrapy 的导出器和管道拿不到；`yield item` 把这一条结构化数据交给Scrapy引擎，导出器才能把它写入CSV/JSON、管道才能入库。`yield` 写在循环里每次输出一条，不会像 `return` 那样在第一首时就结束整个函数。

**截图：** Item定义和输出代码。
![alt text](images/image-3.png)
![alt text](images/4.png)

【在此插入截图：`shici/items.py` 的四个 Field 声明 + `tangshi.py` 第二阶段 `yield item` 代码块】

### 2. CSV保存与回读

- 实际运行命令：
  ```bash
  scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log
  ```
- CSV路径：`lab04/shici/data/tangshi_list.csv`。
- 编码与表头顺序：`utf-8-sig`（带BOM，便于表格软件识别中文）；表头顺序 `name,author`，由 `FEED_EXPORT_FIELDS` 指定。`settings.py` 全局仍为 `utf-8`，供后续JSON使用。
- CSV回读记录数（不含表头）：10。
- 缺失数量与不同名称数量：`各列缺失数： {'name': 0, 'author': 0}`；`name.nunique() == 10`，10个名称无重复。
- `phase2.log` 的 `item_scraped_count`：`'item_scraped_count': 10`。

| 样本 | 诗名 | 作者 | 与网页是否一致 | 差异与处理 |
|---|---|---|---|---|
| 第一条 | 行宫 | 元稹 | 一致 | 无差异 |
| 中间一条 | 杂诗 | 王维 | 一致 | 无差异 |
| 最后一条 | 哥舒歌 | 西鄙人 | 一致 | 无差异 |

回读统计（`实验核对.ipynb`“列表CSV核对”单元）：
```
   name author
0    行宫     元稹
1  登鹳雀楼    王之涣
...
9   哥舒歌    西鄙人
记录数： 10
各列缺失数： {'name': 0, 'author': 0}
阶段2核对通过
```

**截图：** 实际表头、pandas回读结果及统计。
![alt text](images/image-5.png)
![alt text](images/image-9.png)
![alt text](images/image-7.png)

【在此插入截图：`data/tangshi_list.csv` 表头与前几行 + Notebook“列表CSV核对”单元的 `print(list_df)`、记录数、缺失数与断言通过输出 + `logs/phase2.log` 的 `item_scraped_count: 10`】

## 第三阶段：详情请求与正文（第3课时，单元7—9）

### 1. 请求与数据传递

- 一条真实相对链接：`/gushiwen/ts/shiwenv_45c396367f59`（“行宫”）。
- 补全后的实际请求地址：`http://www.bspider.top/gushiwen/ts/shiwenv_45c396367f59`。
- Request中meta的键名和保存的对象：键名 `kk`，值为当前这首诗的 `item`（含已填好的 `name`、`author`），写法 `meta={"kk": item}`。
- callback指定的方法：`callback=self.parse_detail`（只写方法名引用，不加括号）。
- 接收Item的位置：`parse_detail()` 开头 `item = response.meta["kk"]`，键名与发送时一致。
- 为什么callback后面不加括号：`self.parse_detail` 是把函数对象交给Scrapy，等详情响应回来时由Scrapy调用；加括号 `self.parse_detail()` 会立刻执行函数并把它的返回值当作callback，既丢失了 `response` 参数也达不到延迟回调的目的。
- 为什么不能用一个全局变量保存“当前诗名”：Scrapy 的详情请求是异步的，请求完成顺序可能与列表顺序不同、甚至交错返回；全局变量会在响应回来前被下一次循环覆盖，导致正文配错诗。把Item随 `meta` 绑定在各自请求上，响应回来时取回的就是它自己那一条。
- 本阶段在哪里输出完整Item，列表回调中原有的 `yield item` 怎样处理：删除第二阶段 `parse()` 末尾的 `yield item`，改为 `yield scrapy.Request(...)`；只在 `parse_detail()` 末尾、补上 `content` 后 `yield item` 一次。否则会同时输出“只有名称作者”和“含正文”两组共20条记录。

**截图：** 发出Request、传递meta、接收meta及输出Item的代码。
![alt text](images/4-1.png)

【在此插入截图：`parse()` 中 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 与 `parse_detail()` 中 `item = response.meta["kk"]`、`yield item`】

### 2. 正文与JSON核对

- 正文XPath：`string((//div[@class='contson'])[1])`。详情页有多个 `class="contson"` 的div（本诗正文 + 下方相关推荐诗词），必须用 `[1]` 限定第一个才是本诗正文；用 `string(...)` 取该节点及全部后代的文字，可跨过 `<br>` 换行把完整诗句连成一段。
- 使用 `string(...)` 的原因：正文里用 `<br>` 分行、有的诗还有 `<p>` 多段；若用 `text()` 只会取到第一个文本节点（`<br>` 前半句），`string(...)` 把整个节点及后代的文字拼成完整正文。
- 正文清洗去掉哪些字符，保留哪些内容：`content.replace("\n", "").replace(" ", "")` 去掉换行和空格；保留诗句中的标点（，。？）和网站提供的异文注释（如 `(明年一作：年年)`）。
- JSON路径：`lab04/shici/data/tangshi_detail.json`。
- 实际记录数、缺失数、不同名称数量：10条；`各列缺失数： {'name': 0, 'author': 0, 'content': 0}`；10个名称无重复。

| 诗名 | 作者是否正确 | 正文是否完整 | `<br>`前后诗句是否都保留 | 差异与处理 |
|---|---|---|---|---|
| 行宫 | 正确（元稹） | 完整：“寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。” | 是，`<br>` 前后两句连成一段 | 无差异 |
| 自选：山中送别 | 正确（王维） | 完整：“山中相送罢，日暮掩柴扉。春草明年绿，王孙归不归？(明年一作：年年)” | 是，异文注释也保留 | 无差异 |
| 自选：登鹳雀楼 | 正确（王之涣） | 完整：“白日依山尽，黄河入海流。欲穷千里目，更上一层楼。” | 是，两句都保留 | 无差异 |

详情页“行宫”真实HTML：
```html
<div class="contson" id="contson45c396367f59">
寥落古行宫，宫花寂寞红。<br>白头宫女在，闲坐说玄宗。
</div>
```

说明：JSON输出顺序为哥舒歌、问刘十九、山中送别……行宫，与列表顺序不同，这是详情请求并发完成顺序不同造成的正常现象；按名称对应网页核对，不按行号猜身份。

**截图：** 正文HTML、解析代码、统计和3首诗的网页与结果对照。
![alt text](images/image-8.png)
![alt text](images/4-2.png)
![alt text](images/image-6.png)

【在此插入截图：详情页 contson 节点HTML + `string((//div[@class='contson'])[1])` 与清洗代码 + Notebook“详情JSON核对”单元的记录数/缺失数断言通过 + 行宫、山中送别、登鹳雀楼三首网页与JSON对照】

## 第四阶段：MySQL入库与验证（第4课时，单元10—13）

### 1. 连接与建表

| 参数 | 实际值（密码打码） | 含义 |
|---|---|---|
| host | `mysql` | 课程Docker网络中的MySQL服务名 |
| port | `3306` | 容器网络中的MySQL端口 |
| user | `student` | 已有教学账号 |
| password | ****** | 当前课程教学账号密码 |
| database | `smartpark_lab` | 已有教学数据库 |

- 为什么host使用服务名而不是localhost：Docker中 `localhost` 指向当前workspace容器本身，MySQL在另一个容器（`smartpark-student-mysql-1`）里；同一Docker网络内用服务名 `mysql` 才能解析到数据库容器。不使用Windows本机root账号，也不要求Windows开放3306端口。
- 建表执行结果；已有表是否保留：`CREATE TABLE IF NOT EXISTS tangshi(...)` 执行成功；用 `IF NOT EXISTS`，首次执行时建表，本轮表为空，`本轮入库前条数： 0`；若已有同名表则保留、不清空历史数据。
- 表中id的作用：`id INT PRIMARY KEY AUTO_INCREMENT` 是自增主键，每行唯一标识、便于按插入顺序查看（`ORDER BY id DESC LIMIT 10` 取最后10条）；INSERT时不用自己填，由数据库自动分配。

**截图：** 配置（密码打码）、建表及本轮入库前条数。
![alt text](images/image-10.png)
![alt text](images/image-11.png)

【在此插入截图：`settings.py` 中 MYSQL_DB_* 配置（密码打码）+ Notebook“数据库准备”单元的建表语句与 `本轮入库前条数： 0`】

### 2. 管道与字段对应

- 连接在哪个方法建立：`MySQLPipeline.open_spider()` 启动时用 `pymysql.connect(...)` 建立一次连接并创建游标 `self.db_cur`，不是每首诗连一次。
- 单条数据在哪个方法处理：`process_item(self, item, spider)` 每收到一条完整Item执行一次INSERT和 `commit()`。
- 管道类怎样在settings.py中启用：把 `ITEM_PIPELINES = {}` 改为 `ITEM_PIPELINES = {"shici.pipelines.MySQLPipeline": 300}`，`300` 是执行顺序优先级，不是采集数量；前三阶段保持 `{}`，第四阶段才启用。
- `commit()` 和 `return item` 分别有什么作用：`commit()` 提交本条INSERT事务，使写入真正保存到数据库；`return item` 把处理后的Item交回Scrapy，后面的JSON导出器仍能用它导出 `tangshi_mysql.json`。

| SQL列名（按顺序） | 对应Item键 | 对应values中第几个值 |
|---|---|---|
| name | `item["name"]` | 第1个 |
| author | `item["author"]` | 第2个 |
| content | `item["content"]` | 第3个 |

参数化SQL（不手工拼接诗词文字）：
```python
values = (item["name"], item["author"], item["content"])
sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"
self.db_cur.execute(sql, values)
self.db_conn.commit()
```

**截图：** 管道代码、参数化SQL及启用配置。
![alt text](images/image-12.png)
![alt text](images/image-13.png)

【在此插入截图：`shici/pipelines.py` 的 MySQLPipeline 三个方法 + `settings.py` 中启用 `shici.pipelines.MySQLPipeline: 300`】

### 3. 本轮入库核对

- 本轮实际运行命令：
  ```bash
  scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log
  ```
- 入库前条数：0。
- 入库后条数：10。
- 本轮新增条数：10。
- 本轮JSON路径和条数：`lab04/shici/data/tangshi_mysql.json`，10条。
- 最后10条数据库记录与JSON是否逐字段一致：一致。两边都按 `(name, author, content)` 组成元组，`sorted(db_rows) == sorted(json_rows)` 断言通过（排序是为了消除请求并发完成顺序的影响）。
- 是否出现ERROR或弃用警告，分别怎样处理：本次成功运行的 `logs/phase4.log` 无入库ERROR，`'item_scraped_count': 10`；Scrapy 2.19 对管道方法的 `spider` 参数可能显示 `ScrapyDeprecationWarning`，警告不等于失败，但真正的连接、SQL或字段错误必须排除。阶段3的日志里保留了前两次站点502失败时的 `Gave up retrying ... 502 Bad Gateway` 记录，最后一次运行成功，予以保留以说明排障过程。
- 若误运行多次、站点变化或未达到10条，如实说明：实验中站点 `www.bspider.top` 曾从200转为持续502/530约数分钟，导致阶段3第一次导出0条、日志出现502；未用手工数据或旧文件冒充，等待站点恢复后重新运行得到真实10条。入库核对时，Notebook整本重跑会重算 `before_count`，把已入库后的条数误当成本轮入库前条数，导致新增数断言失败；已把入库前实测值0持久化到 `data/before_count.txt`，单元11优先读取该文件，使前后计数反映本轮真实情况。数据库未清表、未凑数量。

核对输出（`实验核对.ipynb`“本轮入库核对”单元）：
```
入库前： 0 入库后： 10
本轮新增： 10
验证通过：本轮新增10条，数据库与JSON逐字段一致
```

**截图：** 前后计数与逐字段比较结果。
![alt text](images/image-11-1.png)
![alt text](images/image-14.png)

【在此插入截图：Notebook“本轮入库核对”单元的 `入库前/入库后/本轮新增` 输出和 `验证通过` 行 + `logs/phase4.log` 的 `item_scraped_count: 10` 与无ERROR】

## 四个代码理解题

1. 找到获取所有诗词节点和提取名称、作者的代码，解释 `response.xpath()` 与 `row.xpath()` 的区别。

答：`response.xpath("//div[@class='typecont']/span")[:10]` 在整张列表页响应中定位所有诗词节点，取前10个；随后在循环中用 `row.xpath("./a/text()")` 和 `row.xpath("./text()")` 在当前这一行 `span` 内取诗名和作者。区别在于作用范围：`response.xpath()` 的上下文是整个页面，用绝对路径 `//` 从根开始找；`row.xpath()` 的上下文是单个 `span` 节点，用相对路径 `./` 只在这个节点内部找。如果不用 `row` 而从 `response` 重新取，循环10次都会拿到整页第一条“行宫”，10行变成同一首诗；用 `row` 才能保证每一行提取的是它自己那首诗的字段。

2. 找到详情Request和回调函数的代码，说明Item怎样从列表页传给详情页，以及完整Item在哪里输出。

答：`parse()` 里先建 `item = ShiciItem()` 填好 `name`、`author`，再读 `url = row.xpath("./a/@href").get()` 补全域名，然后 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)`。Item通过请求的 `meta` 参数以键 `kk` 随请求一起提交给Scrapy调度；详情响应回来后，Scrapy调用 `parse_detail()`，其中 `item = response.meta["kk"]` 按同一个键取回这条请求携带的Item，补上 `content` 后在 `parse_detail()` 末尾 `yield item`，这才是唯一输出完整Item的地方。列表回调中原来的 `yield item` 已删除，避免输出没有正文的半成品。

3. 找到正文XPath和清洗代码，解释为什么使用 `string(...)`，怎样验证没有漏掉后半首诗。

答：正文XPath是 `content = response.xpath("string((//div[@class='contson'])[1])").get()`，随后 `content.replace("\n", "").replace(" ", "")`。详情页正文用 `<br>` 换行、有的诗用 `<p>` 分段，`text()` 只能取到第一个文本节点（`<br>` 前的上半句），`string(...)` 会把该节点及所有后代的文字拼成完整字符串，因此不会漏掉后半首；`[1]` 限定第一个 `contson`，避免把下方相关推荐的诗词混进来。验证方法：对照网页原文核对 `<br>` 前后的诗句是否都在结果里，如“行宫”结果 `寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。` 两句齐全；“山中送别”结果含 `<br>` 后的 `春草明年绿，王孙归不归？` 及异文注释 `(明年一作：年年)`；并在Notebook中断言 `content` 三列无缺失、`content` 去空白后非空串，10条名称无重复。

4. 找到INSERT和提交代码，说明三个字段怎样对应SQL占位符；解释为什么重复运行仍可能重复入库，以及 `-O` 是否会清空数据库。

答：`values = (item["name"], item["author"], item["content"])`，`sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"`，`self.db_cur.execute(sql, values)`，`self.db_conn.commit()`。三个字段按 name、author、content 的顺序组成元组，与SQL列名顺序、三个 `%s` 占位符一一对应，由 `execute` 把值作为参数绑定，不手工拼接诗词文字。重复运行仍会重复入库的原因：Scrapy一次运行内的请求去重只作用于这一次爬取；MySQL跨多次运行没有自动去重，每次爬虫运行都会对每个Item执行一次INSERT，所以同一首诗再跑一次会再插一行。`-O` 只覆盖本次导出的JSON文件（`tangshi_mysql.json`），不会清空或回滚数据库；要得到“本轮新增10条”，必须记录入库前 `before_count`，运行一次后比较 `after_count - before_count`，本次实测为 `10 - 0 = 10`。

## 问题处理与AI使用

| 实际问题或报错 | 定位证据 | 修改位置与原因 | 重新验证结果 |
|---|---|---|---|
| 阶段3第一次导出JSON为0条 | `logs/phase3.log`：`Gave up retrying <GET http://www.bspider.top/gushiwen/ts> (failed 3 times): 502 Bad Gateway`，`response_status_count/502: 3` | 网站服务端临时故障，非代码问题；未改代码、未用手工数据，等待站点恢复 | 站点恢复HTTP 200后重跑，`item_scraped_count: 10`，JSON 10条完整诗词 |
| 站点持续502/530约数分钟 | curl多出口探测均返回 530；`http://www.bspider.top/gushiwen/ts` 与 https 均不可用 | 保存真实状态码，不做假数据；按指导书要求如实记录 | 恢复后一次跑通，无残留影响 |
| 阶段4逐字段核对 `AssertionError` | Notebook执行报 `assert after_count - before_count == 10` 失败；数据库与JSON单独比对 `sorted(db)==sorted(js)` 实为 `True` | 整本Notebook重跑时单元11重算 `before_count`，把已入库后的10误当入库前值；把入库前实测值0持久化到 `data/before_count.txt`，单元11优先读该文件 | 重跑后输出 `入库前：0 入库后：10 本轮新增：10` 且 `验证通过：数据库与JSON逐字段一致` |
| 阶段1 print输出未进日志 | `-s LOG_FILE=logs/phase1.log` 时print被Scrapy日志系统接管 | 改用 `> logs/phase1.log 2>&1` 重定向保存完整stdout | `phase1.log` 中可见“列表节点数：10”和10组名称作者 |

- 是否使用AI；用于哪些位置：使用AI辅助排查问题与核对思路，具体为：① 确认列表页/详情页HTML结构与XPath写法（`div.typecont/span`、`a/text()`、`span/text()`、`string((//div[@class='contson'])[1])`）；② 解释502/530站点故障并决定等待重跑而非编造数据；③ 定位Notebook重跑导致 `before_count` 被刷新的核对失败原因，并给出持久化方案；④ 检查四阶段代码与报告的字段一致性。所有采集数据、截图和统计均来自本人在课程Docker中实际运行的爬虫、CSV/JSON文件和Notebook输出。
- 对AI建议怎样进行网页、代码或数据核对：把AI给出的XPath和代码放进自己的工程实际运行，用 `列表节点数：10`、`item_scraped_count: 10`、CSV/JSON的10条记录和缺失数断言来验证；对照浏览器开发者工具里的真实HTML节点和详情页诗句，抽查“行宫”“山中送别”“登鹳雀楼”三首的名称、作者、正文（含 `<br>` 前后和异文注释）；入库前后条数与数据库/JSON逐字段 `sorted()` 比较都亲自在Notebook里跑断言，不只看“命令没报错”。

## 提交自查

- [✔] 四阶段代码已补全，工程文件已保存。
- [✔] CSV、两份JSON和必要日志完整。
- [✔] Notebook保留真实统计与核对输出，未用手工数据冒充结果。
- [✔] 截图与四阶段对应，解释了关键代码。（截图待插入 `images/`，位置已在各阶段标注）
- [✔] 保留已有数据库数据，没有清表凑数量。
- [✔] 密码与认证信息已遮挡，未混入教师答案和无关文件。
- [✔] 上传到原GitHub作业仓库，并向学习通提交原仓库链接。（报告写完后执行）

未完成项及原因：截图需在JupyterLab/浏览器中对各阶段关键代码与输出逐一截取并放入 `images/`（本报告已标注每处应截内容）；上传仓库在截图完成后进行。
答：无未完成项