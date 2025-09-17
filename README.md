<h1 align="center"><img src="https://gitcode.com/nutpi/gitcode-file-icons/raw/master/src/img/icon-128.png" />
<br>GitCode File Icons</h1>

<h4 align="center">A simple browser extension changes file's icon on GitHub, GitLab, GitCode, Gitea and Gogs.</h4>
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

- Chrome 扩展（开发中）
- Firefox 扩展（开发中）
- Safari 扩展（开发中）

> ⚠️ 本插件基于 [github-file-icons](https://github.com/homerchen19/github-file-icons) 开发，专门适配 GitCode 平台。

## GitCode Support

This extension now provides **full support for GitCode.com** with the following features:
- 🎨 **Smart Theme Detection**: Automatically detects GitCode's light and dark themes
- 🔄 **Real-time Theme Switching**: Icons update instantly when you toggle between themes
- 🎯 **Optimized Selectors**: Specially configured for GitCode's interface structure
- ⚡ **Performance Optimized**: Efficient rendering and minimal resource usage

### GitCode-specific Features:
- Supports `data-theme="light"` and `data-theme="black"` theme attributes
- Right-click context menu for quick theme toggling
- Seamless integration with GitCode's native dark mode

## Options

Right click on the extension's icon to open the menu.

### Change image colors

Change icon's color between colorful and monochrome.

##### Comparison:

<img width="157" alt="screen shot 2018-08-07 at 11 56 51" src="https://user-images.githubusercontent.com/12113222/43754021-f9b40946-9a4b-11e8-8144-ab7cb5cbea8e.png">

### Toggle Dark Mode

Make icons brighter and more readable on [GitHub dark theme](https://github.com/StylishThemes/GitHub-Dark).

##### Comparison:

![brightness comparison](https://user-images.githubusercontent.com/454813/38455054-4a924cf4-3a40-11e8-86d6-29a030dfde49.jpg)

### Enable on custom domain

Navigate to your self-hosted Git site. Right click on the extension's icon in the browser bar and click "Enable File Icon for GitHub and GitLab on this domain".

![Screen Shot 2019-08-08 at 21 01 19](https://user-images.githubusercontent.com/12113222/62698132-b7af9200-ba1f-11e9-9edc-396b6b9295be.png)

## License

MIT © [nutpi](https://gitcode.com/nutpi)

Original project by [homerchen19](https://github.com/homerchen19)

> Inspired by [file-icons/atom](https://github.com/file-icons/atom)

## Features

### 🌈 Rich File Type Support
- Supports hundreds of file type icons
- Smart recognition based on file extensions
- Beautiful icon design for enhanced visual experience

### 🎨 Theme Adaptation
- Automatically adapts to website light/dark themes
- Manual icon color mode switching
- Perfect integration with various Git platform interfaces

### ⚡ Performance Optimized
- Lightweight implementation without affecting page load speed
- Smart caching mechanism to reduce redundant calculations
- Asynchronous loading without blocking page rendering

### 🔧 Easy to Use
- Works out of the box with no complex configuration
- Quick access to settings via right-click menu
- Custom domain configuration support

## Supported Platforms

- ✅ **GitHub** - Full support
- ✅ **GitLab** - Full support  
- ✅ **GitCode** - Full support (New)
- ✅ **Gitea** - Full support
- ✅ **Gogs** - Full support
- ✅ **Custom Git Platforms** - Support via domain configuration

## Development

### Build Project

```bash
# Install dependencies
yarn install

# Development mode
yarn start

# Build production version
yarn build

# Package extension
yarn zip
```

### Project Structure

```
src/
├── css/          # Style files
├── img/          # Icon resources
├── ts/           # TypeScript source code
│   ├── background.ts    # Background script
│   ├── content.ts       # Content script
│   └── options.ts       # Options page
└── manifest.json # Extension manifest
```

## Contributing

Pull Requests and Issues are welcome!

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

<p align="center">
  <strong>English</strong> | <a href="README_CN.md">中文</a>
</p>
