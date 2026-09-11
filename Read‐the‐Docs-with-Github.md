[![Documentation Status](https://readthedocs.org/projects/getstarted/badge)](https://readthedocs.org/projects/getstarted/builds)
[![GitHub Release](https://img.shields.io/github/v/release/zhyantao/getstarted)](https://github.com/zhyantao/getstarted/releases)

# 1. 环境部署

项目使用 Python 3.10.14。建议在独立虚拟环境中安装依赖，避免污染系统 Python。

## 1.1. 准备仓库

在 GitHub 上创建仓库（以下以 `notebook` 为例），然后克隆到本地：

```bash
git clone https://github.com/<your_github_username>/notebook.git
```

将[源代码压缩包](https://github.com/zhyantao/getstarted/archive/refs/heads/master.zip)解压，并把其中的全部内容复制到 `notebook` 文件夹。

## 1.2. 安装系统依赖

### 1.2.1. Windows

先安装 [MSYS2](./docs/cli/msys2.md)，然后在 MSYS2 MinGW 64-bit 终端中执行：

```bash
pacman -Syu
pacman -S --needed mingw-w64-x86_64-cairo mingw-w64-x86_64-gtk2 \
  mingw-w64-x86_64-graphviz mingw-w64-x86_64-openjdk
```

### 1.2.2. Linux（Ubuntu/Debian）

```bash
sudo apt-get update
sudo apt-get install -y libcairo2 libcairo2-dev pkg-config graphviz default-jre \
  fonts-noto-cjk language-pack-zh-hans woff2
```

### 1.2.3. macOS

安装 Xcode Command Line Tools（如已安装可跳过）：

```bash
xcode-select --install
```

使用 Homebrew 安装 Cairo、Graphviz、Java 和 Python 版本管理工具：

```bash
brew update
brew install cairo graphviz openjdk@17 pkg-config pyenv

sudo ln -sfn "$(brew --prefix openjdk@17)/libexec/openjdk.jdk" \
  /Library/Java/JavaVirtualMachines/openjdk-17.jdk

pyenv install -s 3.10.14
pyenv local 3.10.14
```

如果 `pyenv` 命令不可用，请按照 `brew info pyenv` 的提示完成 shell 初始化，然后重新打开终端。

## 1.3. 安装 TeX Live

### 1.3.1. Linux

```bash
wget https://mirror.ctan.org/systems/texlive/tlnet/install-tl-unx.tar.gz
tar -xvzf install-tl-unx.tar.gz
cd install-tl-*

sudo ./install-tl
# 在 <Enter Command> 提示后输入 I

sudo cpan -i File::HomeDir
```

安装完成后，按照安装程序输出的实际目录，将 TeX Live 的 `bin`、手册和信息页路径加入 `~/.bashrc`。

### 1.3.2. macOS

```bash
brew install --cask mactex-no-gui
```

安装后重新打开终端，并确认 TeX Live 已加入环境变量：

```bash
export PATH="/Library/TeX/texbin:$PATH"
```

如需永久生效，将上述 `export` 命令加入 `~/.zshrc`。

Windows 用户可通过 [TeX Live 安装指南](https://www.tug.org/texlive/quickinstall.html)安装。

## 1.4. 安装 Node.js 和项目依赖

安装 Node.js 的当前 LTS 版本。macOS 用户可以使用 Homebrew：

```bash
brew install node
```

确认 `node` 和 `npm` 可用后，进入项目目录安装依赖：

```bash
cd notebook
npm install
```

## 1.5. 创建 Python 虚拟环境

Linux 和 macOS：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Windows PowerShell：

```powershell
py -3.10 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

确认当前解释器版本为 Python 3.10.14：

```bash
python --version
```

## 1.6. 构建并预览文档

```bash
make html
```

构建结果位于 `build/html/index.html`，使用浏览器打开即可预览。

## 1.7. 提交修改

```bash
git add .
git commit -m "v1.0.0"
git pull --rebase
git push
```

登录 [Read the Docs](https://readthedocs.org/)，导入刚创建的 GitHub 项目 `notebook`。构建完成后即可在线阅读文档。

# 2. 撰写文档

1. 将文章放入 `notebook/docs`，格式可以是 Markdown 或 reStructuredText。
2. 在 `notebook` 目录运行 `make html`。
3. 打开 `notebook/build/html/index.html` 检查构建结果，确认无误后提交代码。
4. 等待 Read the Docs 完成新构建后查看在线文档。

# 3. 注意事项

在 `notebook/docs` 下添加文章后，需要在 `notebook/docs/index.md` 中添加对应记录。
