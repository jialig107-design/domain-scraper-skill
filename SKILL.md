---
name: domain-scraper
description: 房地产网站图片爬虫开发模板。当你需要为任何房地产/房源网站（如 domain.com.au、realestate.com.au、zillow 等）开发图片爬虫时使用此 skill。包含反爬虫绕过策略、图片过滤模式、相册导航方法等经过实战验证的经验。当你需要创建房源图片爬虫、训练其他网站的爬虫 agent、或参考反爬虫爬虫的开发模式时触发。
---

# 房地产网站图片爬虫开发模板

此 skill 基于 domain.com.au 的实战经验，提炼出通用的房地产网站图片爬虫开发方法论。

## 核心架构

```
项目结构：
  domain_scraper_chrome.py    # 主爬虫脚本
  requirements.txt            # playwright, requests, beautifulsoup4
  data/
    chrome_profile/           # Chrome 持久化配置（绕过反爬）
    round_<id>/               # 轮次目录
      property_N/             # 房源目录
        image_N.webp          # 图片文件
```

## 反爬虫绕过策略（按优先级排列）

### 可以用的方法（已验证有效）

1. **本机 Chrome + launch_persistent_context**（最有效）
   ```python
   context = await p.chromium.launch_persistent_context(
       user_data_dir="data/chrome_profile",
       headless=False,  # 必须可见
       executable_path="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome",
       channel="chrome",
   )
   ```
   原因：真实浏览器指纹（cookies、localStorage、已登录状态、硬件指纹），Akamai 无法区分。

2. **从主页逐步导航**（而非直接跳转搜索页）
   ```
   主页 → 点击导航链接 → 搜索页 → 筛选条件
   ```
   原因：直接跳转搜索页会触发 Akamai 规则。逐步导航模拟真实用户行为。

3. **wait_until="domcontentloaded"**（非 "networkidle"）
   - `networkidle` 可能超时（持续的网络请求）
   - `domcontentloaded` 足够

### 已经试过但无效的方法

| 方法 | 结果 |
|------|------|
| 直接 HTTP 请求 (curl/requests) | Access Denied (403) |
| Playwright 无头模式 | Access Denied |
| Playwright + playwright-stealth | Access Denied |
| Playwright + JS 注入隐藏 webdriver | Access Denied |
| Selenium + selenium-stealth | Access Denied |
| undetected-chromedriver | ARM Mac 不兼容 |

## 房源链接提取模式

**关键：不要假设 URL 格式，必须从实际页面中调试获取。**

domain.com.au 的实际格式：
```
/{address}-{suburb}-{state}-{postcode}-{numeric_id}
例如: /1209-161-clarence-street-sydney-nsw-2000-18120190
```

**调试方法：**
```python
links = await page.query_selector_all("a[href]")
for link in links:
    href = await link.get_attribute("href")
    if href:
        print(href)  # 先看所有链接，再找模式
```

**提取逻辑模板：**
```python
# 1. 定义要排除的导航/非房源链接
skip = ["/rent/", "/sale/", "/advice/", "/news/", "?page=", "?ptype="]

# 2. 找到真正的房源链接模式（以数字 ID 结尾）
if re.search(r"-\d{5,}$", href) and domain in href:
    urls.append(full_url)
```

## 图片提取策略

### 第一步：确定图片 CDN 域名

图片通常不在主站域名下。domain.com.au 使用 `domainstatic.com.au`。

**调试：** 打印详情页所有 `<img>` 的 src，找出实际 CDN 域名。

### 第二步：区分展示图 vs 辅助图

Domain 的例子（11 张图片中的分类）：

| 类型 | 特征 | 处理 |
|------|------|------|
| 房源展示图 | alt 含 "Image N"、大尺寸 | ✅ 保留 |
| 经纪人头像 | 180x180、alt 是人名 | ❌ 排除 |
| 中介 logo | alt 含 "agency"/"logo" | ❌ 排除 |
| Google 地图 | src 含 "maps.googleapis" | ❌ 排除 |
| UI 图标 | 小尺寸(如 80x80) | ❌ 排除 |
| Powered by logo | src 含 "domain-insight" | ❌ 排除 |

**过滤逻辑模板：**
```python
def is_valid(url, alt):
    # 排除类
    exclude = ["icon", "logo", "map", "badge", "verified", "star",
               "avatar", "agent", "agency", "googleapis"]
    if any(x in url.lower() for x in exclude):
        return False
    # CDN 域名白名单
    if not any(d in url for d in ["domainstatic.com.au", "domain.com.au"]):
        return False
    # alt 文本：展示图含 "Image"，非展示图不含
    if alt and "image" not in alt.lower():
        return False
    # 尺寸过滤
    if re.search(r"/(\d+)x(\d+)/", url):
        w, h = int(m.group(1)), int(m.group(2))
        if w < 400 or h < 300:
            return False
    return True
```

## 相册导航

大多数房源网站使用相册弹窗展示图片。Domain 的做法：

1. 点击 "Photos" 按钮打开相册
2. 键盘右箭头翻页
3. 每次翻页后从 DOM 收集新图片
4. 连续 3 次无新图则停止

```python
# 打开相册
photos_btn = await page.query_selector('button[aria-label="Launch Photos"]')
await photos_btn.click()

# 翻页收集
for attempt in range(50):
    collect_images_from_dom()
    if no_new_images_for_3_attempts:
        break
    await page.keyboard.press("ArrowRight")
    await asyncio.sleep(0.8)
```

## 图片下载

- CDN 通常支持 webp 格式，保留原始格式
- 根据响应 Content-Type 确定扩展名
- 下载前先检查文件是否已存在（断点续传）
- 每次下载间隔 0.3-0.8 秒（不要过快）

```python
resp = requests.get(url, timeout=30)
content_type = resp.headers.get("content-type", "")
if "webp" in content_type:
    dest = dest.with_suffix(".webp")
dest.write_bytes(resp.content)
```

## 开发调试流程（核心）

这是最重要的部分——当你在新网站上开发爬虫时遵循此流程：

### 流程 1: 验证连通性
```
先用 Playwright + headless=False 访问主页 → 确认不被阻止
```

### 流程 2: 分析页面结构
```python
# 打印所有链接找房源 URL 模式
links = await page.query_selector_all("a[href]")
for l in links:
    print(await l.get_attribute("href"))

# 打印所有图片找 CDN 域名和展示图特征
imgs = await page.query_selector_all("img")
for i in imgs:
    print(i.get_attribute("src"), i.get_attribute("alt"))
```

### 流程 3: 逐步实现
```
1. 访问主页 → 验证
2. 导航到搜索页 → 验证
3. 提取房源链接 → 验证数量
4. 访问详情页 → 验证图片
5. 下载图片 → 验证内容
```

### 流程 4: 迭代优化
- 每步验证输出，不要全部写完再测试
- 选择器不对 → 继续打印分析
- 被阻止 → 回退到更简单的导航方式
- 图片不全 → 找相册/翻页按钮

## 环境依赖

```
playwright==1.48.0
requests==2.32.3
beautifulsoup4==4.12.3
```

需要额外安装：`python3 -m playwright install chromium`

macOS 上需要本机 Chrome：`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`

## 为新网站训练 Agent 的步骤

1. 将 `domain_scraper_chrome.py` 复制并重命名
2. 修改 `BASE_URL` 为目标网站
3. 走一遍"开发调试流程"找出：
   - 房源链接模式
   - 图片 CDN 域名
   - 相册打开方式
4. 调整 `_get_listing_urls()` 和 `_get_property_images()` 的选择器
5. 调整 `_is_valid_property_image()` 的过滤规则
6. 测试 → 修正 → 测试 → 完成
7. 为新网站创建对应的 agent 文件
