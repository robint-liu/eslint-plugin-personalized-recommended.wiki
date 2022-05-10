# @opd-fe/util
### 业务开发中常用的前端工具函数集合

### 安装及用法
1. NPM
```bash
npm install @opd-fe/util
```
```bash
yarn add common-function-utils
```
```js
// ES module：
import { isCC } from "@opd-fe/util"
isCC(); // if it`s CC client, you will get true.

// CommonJs：
var opdUtils = require("@opd-fe/util");
opdUtils.isCC();  // if it`s CC client, you will get true.
```

2. 直接用 \<script> 引入，加载后会在window上会挂载 util，具体URL请查看 <a href="">CDN files</a>
```html
<script crossorigin="anonymous" type="application/javascript" src="CDN URL" ></script>
<script>
    const isCC = window.util.isCC(); // if it`s CC client, you will get true.
</script>
```
### 文档
<h4>请点击 <a href="https://git-opd.nie.netease.com/fe/infra/lib/util/-/wikis/home">Gitlab Wiki</a> 并前往查看</h4>

### CLI 介绍
```bash    
# 当源文件更改时重新构建并输出bundles
npm run dev

# 当源文件更改时重新构建并输出API文档
npm run docs

# 构建并输出API文档和bundles
npm run build

# 单元测试
npm run test

# 代码检查
npm run lint

# 代码格式化
npm run format
```
    

### 发布及部署
```
通过配置Gitlab CI/CD来启动特定的测试、构建、publish、上传CDN等job
```
