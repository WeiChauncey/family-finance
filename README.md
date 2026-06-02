[README.md](https://github.com/user-attachments/files/28494694/README.md)
# 家庭财务仪表盘

> 夫妻共同记账 · 季度资产汇总 · 年度目标追踪  
> 数据存储在 GitHub Gist（私有），完全免费

---

## 部署步骤（约 5 分钟）

### 第一步：上传到 GitHub

1. 登录 [github.com](https://github.com)
2. 点击右上角 **+** → **New repository**
3. 仓库名填：`family-finance`
4. 选择 **Public**（GitHub Pages 免费版需要公开仓库）
5. 点击 **Create repository**
6. 将 `index.html` 上传到仓库根目录

### 第二步：开启 GitHub Pages

1. 进入仓库 → **Settings** → 左侧 **Pages**
2. Source 选择 **Deploy from a branch**
3. Branch 选 **main**，目录选 **/ (root)**
4. 点击 **Save**
5. 等待约 1 分钟，页面地址会显示为：  
   `https://你的用户名.github.io/family-finance`

### 第三步：创建 GitHub Token（两人共用一个）

1. 访问 [github.com/settings/tokens/new](https://github.com/settings/tokens/new)
2. Note 填写：`家庭财务`
3. Expiration 选 **No expiration**
4. 勾选权限：☑ **gist**
5. 点击 **Generate token**，复制 Token（只显示一次！）

### 第四步：首次登录

1. 打开你的网页地址
2. 粘贴 Token，填写自己的姓名
3. 点击「开始使用」

**另一位伴侣：** 打开同一个网址，粘贴同一个 Token，填写自己的姓名即可。

---

## 功能说明

| 功能 | 说明 |
|------|------|
| **季度概览** | 自动汇总资产、对比上季度、分布图 |
| **年度目标** | 设定目标金额，进度条实时显示 |
| **月度记录** | 两人分别录入，自动合并汇总 |
| **导入 CSV** | 批量导入历史数据，支持拖拽上传 |
| **云端同步** | 数据存储在私有 Gist，换设备自动加载 |

---

## 数据安全

- Token 仅保存在**本机浏览器**（localStorage），不经过任何第三方服务器
- 数据存在你的 GitHub 账号下的**私有 Gist**
- 所有请求直接访问 GitHub API，无中间层

---

## 本地运行（不部署）

```bash
# 直接用浏览器打开 index.html 即可
open index.html
```
