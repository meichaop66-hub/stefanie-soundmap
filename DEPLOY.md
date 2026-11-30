# 部署说明 · 一路听下去（孙燕姿音乐地图）

> 治理口径：协作规矩以规范仓 `standards-governance` 0.3.0 为唯一主纲（先到规范仓找规矩，再按需查索引）；本仓文档只写角色名，不绑定具体智能体。

## 这是什么

纯静态站点，**没有构建步骤**。仓库根目录就是发布目录：

```
index.html          ← 入口
images/ch1.webp     ← 第一章插画
images/ch2.webp ~ ch5.webp  ← 第二至五章插画（已备好，章节未开放）
```

不需要 `npm install`，不需要打包，不需要 Node 环境。

---

## 方式一：Cloudflare Pages 连接 Git（推荐，一次配置长期自动部署）

1. 登录 Cloudflare Dashboard → **Workers & Pages**
2. 点 **Create** → 选 **Pages** → **Connect to Git**
3. 授权并选择仓库 **`meichaop66-hub/stefanie-soundmap`**
4. 分支选 **`main`**
5. 构建设置：

   | 项目 | 填什么 |
   |---|---|
   | Framework preset | **None** |
   | Build command | **（留空）** |
   | Build output directory | **`/`** |
   | Root directory | **（留空）** |

6. 点 **Save and Deploy**

首次部署约 30 秒。之后每次 push 到 `main` 会自动重新部署。

> 如果第 5 步的 Build output directory 不接受 `/`，改填 `.`（当前目录），效果相同。

---

## 方式二：wrangler 命令行直传（不接 Git）

需要两个值：`CLOUDFLARE_API_TOKEN` 和 `CLOUDFLARE_ACCOUNT_ID`。

```bash
export CLOUDFLARE_API_TOKEN="<你的 token>"
export CLOUDFLARE_ACCOUNT_ID="<你的 account id>"

npx wrangler pages deploy . --project-name=stefanie-soundmap
```

Token 权限需要 **Cloudflare Pages: Edit**。

---

## 关于本次交付

这个沙箱里**没有 Cloudflare 凭据**（无 `CLOUDFLARE_API_TOKEN`、无 `CLOUDFLARE_ACCOUNT_ID`、无 `~/.wrangler` 登录态），所以**没有执行实际部署**。

两种补齐方式，任选其一：

- 按上面「方式一」在 Cloudflare 后台点几下（最快，且以后自动部署）
- 把 `CLOUDFLARE_API_TOKEN` 和 `CLOUDFLARE_ACCOUNT_ID` 给我，我用「方式二」直接推上去

---

## 本地预览

```bash
cd stefanie-soundmap
python3 -m http.server 8000
# 打开 http://localhost:8000
```

直接双击 `index.html` 也能玩，但 `file://` 下 localStorage 行为因浏览器而异，建议用上面的本地服务器。

---

## 内容与版权约定（改内容时请遵守）

- 歌词**每首最多引用一两句**，加引号并标注歌名，只作线索或题眼；不整段、不连续多句、不整首引用
- 不搬运百科或媒体原文，叙述文字全部原创
- **不内嵌音频和 MV**，需要听歌跳转官方平台（页面里已有 QQ 音乐 / 网易云 / Spotify 三个入口）
- 不使用高清专辑封面大图和写真；章节视觉全部为原创插画

当前第一章只引用了《天黑黑》一句：「原来外婆的道理早就唱给我听，下起雨，也要勇敢前进。」

---

## 进度存档说明

玩家的探索进度存在浏览器 `localStorage`（键名 `stefanie-soundmap-v1`），**只在这台设备的这个浏览器里有效**。换设备、换浏览器、或清除站点数据后进度会重置。右上角「重置」可手动清空。
