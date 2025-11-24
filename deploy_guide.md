# 个人网站发布指南 (GitHub Pages)

这是将你的 "My_Learning_Log" 网站发布到公网的操作步骤。

确保你的终端当前在 My_Learning_Log 目录下（如果不在，输入 cd "D:\Documents\Desktop\coding coach\My_Learning_Log"）

## 前置条件：确保 Git 已安装
重启 Cursor 后，在终端运行以下命令验证：
```powershell
git --version
```
如果显示版本号（如 `git version 2.x.x`），则继续下一步。

---

## 第一步：初始化 Git 仓库 (仅需做一次)
请在终端中逐行运行以下命令（确保当前目录是 `My_Learning_Log`）：

```powershell
# 1. 初始化仓库
git init

# 2. 配置忽略文件 (防止上传垃圾文件)
echo "venv/" > .gitignore
echo "__pycache__/" >> .gitignore
echo "site/" >> .gitignore

# 3. 提交现有代码
git add .
git commit -m "Initial commit: My Learning Log website"
```

---

## 第二步：关联 GitHub (仅需做一次)

1.  去 [GitHub](https://github.com/new) 创建一个新的仓库（Repository），名字建议叫 `learning-log`，选择 Public。
2.  创建成功后，GitHub 会给你一个 HTTPS 链接，格式如：`https://github.com/你的用户名/learning-log.git`。
3.  回到终端，替换下面命令中的 URL 为你自己的，然后运行：

```powershell
# 注意：把下面的 URL 换成你刚刚复制的那个！
git remote add origin https://github.com/YOUR_USERNAME/learning-log.git

git branch -M main
git push -u origin main
```
*(如果弹出登录框，请输入你的 GitHub 账号密码或 Token)*

---

## 第三步：一键发布网站 (每次更新都要做)

每当你写完新笔记，想让别人看到时，运行：

```powershell
.\venv\Scripts\mkdocs gh-deploy
```

等待命令运行完毕，它会生成一个链接（通常是 `https://你的用户名.github.io/learning-log/`），这个链接就是你的网站公网地址！

