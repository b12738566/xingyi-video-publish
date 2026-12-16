# 发布到 GitHub Pages（约 3 分钟）

本地仓库已就绪：`D:\备份\越南团队项目\xingyi-video-publish-site`

## 1. 在 GitHub 创建空仓库

1. 打开 https://github.com/new  
2. **Repository name**：`xingyi-video-publish`  
3. 选 **Public**  
4. **不要**勾选 “Add a README”  
5. 点 **Create repository**

## 2. 推送代码（在 PowerShell 执行）

把 `你的GitHub用户名` 换成自己的：

```powershell
cd "D:\备份\越南团队项目\xingyi-video-publish-site"
git branch -M main
git remote add origin https://github.com/你的GitHub用户名/xingyi-video-publish.git
git push -u origin main
```

若提示登录，用浏览器或 Personal Access Token。

## 3. 开启 GitHub Pages

1. 仓库 → **Settings** → **Pages**  
2. **Build and deployment** → Source：**Deploy from a branch**  
3. Branch：`main` / 文件夹：`/ (root)`  
4. Save，等待 1～3 分钟

## 4. 填 TikTok 开发者后台

你的 GitHub 用户名为 `b12738566` 时：

| 字段 | URL |
|------|-----|
| 网站 URL | `https://b12738566.github.io/xingyi-video-publish/` |
| 服务条款 | `https://b12738566.github.io/xingyi-video-publish/terms.html` |
| 隐私政策 | `https://b12738566.github.io/xingyi-video-publish/privacy.html` |

## 5. URL 验证（TikTok 应用页）

Production 模式下点 **URL properties**，按提示把验证文件放到仓库根目录并 push。