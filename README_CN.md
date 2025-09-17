<h1 align="center"><img src="https://raw.gitcode.com/nutpi/gitcode-file-icons/raw/master/src/img/icon-128.png" />
<br>GitCode 文件图标</h1>

<h4 align="center">一个简单的浏览器扩展，为 GitHub、GitLab、GitCode、Gitea 和 Gogs 上的文件提供不同的图标。</h4>
<br>
<p align="center">
  <a target="_blank" href="https://opensource.org/licenses/MIT" title="License: MIT"><img src="https://img.shields.io/badge/License-MIT-blue.svg"></a>
  <a target="_blank" href="http://makeapullrequest.com" title="PRs Welcome"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
  <a href="https://apps.apple.com/app/file-icons-for-github/id1631366167"><img src="https://badgen.net/badge/icon/Safari/blue?icon=apple&label"></a>
  <a href="https://chrome.google.com/webstore/detail/github-file-icons/ficfmibkjjnpogdcfhfokmihanoldbfe"><img src="https://badgen.net/badge/icon/Chrome/blue?icon=chrome&label"></a>
  <a href="https://addons.mozilla.org/en-US/firefox/addon/github-file-icons/"><img src="https://badgen.net/badge/icon/Firefox/blue?icon=firefox&label"></a>
</p>

<p align="center">
  <img width="45%" alt="light mode" src="https://user-images.githubusercontent.com/17788706/175958592-61fe3ca2-9d97-4419-a35e-4da4bac6230c.png">&nbsp; &nbsp; &nbsp; &nbsp;
  <img width="45%" alt="dark mode" src="https://user-images.githubusercontent.com/17788706/175958583-7d9386dd-44ee-4215-8f4f-c4b9b6151a3e.png">
</p>

## 安装

- <a href="https://chrome.google.com/webstore/detail/github-file-icons/ficfmibkjjnpogdcfhfokmihanoldbfe">Chrome 扩展</a>
- <a href="https://addons.mozilla.org/en-US/firefox/addon/github-file-icons/">Firefox 扩展</a>
- <a href="https://apps.apple.com/app/file-icons-for-github/id1631366167">Safari 扩展</a> 由 <a href="https://github.com/christopherpickering">@christopherpickering</a> 构建

> ⚠️ 如果您喜欢 Safari 扩展，请考虑[贡献](https://github.com/sponsors/christopherpickering)以帮助支付 App Store 费用。

## GitCode 支持

本扩展现在为 **GitCode.com 提供完整支持**，具有以下特性：
- 🎨 **智能主题检测**：自动检测 GitCode 的明亮和暗黑主题
- 🔄 **实时主题切换**：当您切换主题时，图标会立即更新
- 🎯 **优化选择器**：专门为 GitCode 的界面结构配置
- ⚡ **性能优化**：高效渲染和最小资源使用

### GitCode 专属功能：
- 支持 `data-theme="light"` 和 `data-theme="black"` 主题属性
- 右键上下文菜单快速主题切换
- 与 GitCode 原生暗黑模式无缝集成

## 选项

右键点击扩展图标打开菜单。

### 更改图像颜色

在彩色和单色之间切换图标颜色。

##### 对比：

<img width="157" alt="screen shot 2018-08-07 at 11 56 51" src="https://user-images.githubusercontent.com/12113222/43754021-f9b40946-9a4b-11e8-8144-ab7cb5cbea8e.png">

### 切换暗黑模式

使图标在 [GitHub 暗黑主题](https://github.com/StylishThemes/GitHub-Dark) 下更亮、更易读。

##### 对比：

![brightness comparison](https://user-images.githubusercontent.com/454813/38455054-4a924cf4-3a40-11e8-86d6-29a030dfde49.jpg)

### 在自定义域名上启用

导航到您的自托管 Git 站点。右键点击浏览器栏中的扩展图标，然后点击"在此域名上启用 GitHub 和 GitLab 文件图标"。

![Screen Shot 2019-08-08 at 21 01 19](https://user-images.githubusercontent.com/12113222/62698132-b7af9200-ba1f-11e9-9edc-396b6b9295be.png)

## 功能特性

### 🌈 丰富的文件类型支持
- 支持数百种文件类型的图标显示
- 基于文件扩展名智能识别
- 美观的图标设计，提升视觉体验

### 🎨 主题适配
- 自动适配网站的明亮/暗黑主题
- 支持手动切换图标颜色模式
- 完美融入各种 Git 平台的界面设计

### ⚡ 性能优化
- 轻量级实现，不影响页面加载速度
- 智能缓存机制，减少重复计算
- 异步加载，不阻塞页面渲染

### 🔧 易于使用
- 安装即用，无需复杂配置
- 右键菜单快速访问设置
- 支持自定义域名配置

## 支持的平台

- ✅ **GitHub** - 完整支持
- ✅ **GitLab** - 完整支持  
- ✅ **GitCode** - 完整支持（新增）
- ✅ **Gitea** - 完整支持
- ✅ **Gogs** - 完整支持
- ✅ **自定义 Git 平台** - 通过域名配置支持

## 开发

### 构建项目

```bash
# 安装依赖
yarn install

# 开发模式
yarn start

# 构建生产版本
yarn build

# 打包扩展
yarn zip
```

### 项目结构

```
src/
├── css/          # 样式文件
├── img/          # 图标资源
├── ts/           # TypeScript 源码
│   ├── background.ts    # 后台脚本
│   ├── content.ts       # 内容脚本
│   └── options.ts       # 选项页面
└── manifest.json # 扩展清单
```

## 贡献

欢迎提交 Pull Request 和 Issue！

1. Fork 本仓库
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

## 许可证

MIT © [nutpi](https://gitcode.com/nutpi)

原始项目由 [homerchen19](https://github.com/homerchen19) 创建

> 灵感来源于 [file-icons/atom](https://github.com/file-icons/atom)

---

<p align="center">
  <a href="README.md">English</a> | <strong>中文</strong>
</p>
