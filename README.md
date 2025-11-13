# 微前端 iframe 示例（React + Angular 子应用）

这是一个最小 demo：

- `host/`：宿主页面，使用 iframe 加载子应用并示范父子通信。
- `react-micro/`：React 子应用（使用 CDN + Babel，无需构建），示例端口 5001。
- Angular 子应用未包含在仓库内；README 包含如何使用 Angular CLI 快速创建并在端口 5002 上运行的说明，便于与 host 集成。

## 目标

用一个非常轻量的方式演示如何用 iframe 将 React / Angular 作为微前端子应用加载到 Host 中，包含简单的父子 postMessage 通信示例。

## 快速运行（Windows PowerShell）

先确保你有 Node.js（用于 npx）以及网络能访问 npm registry。

在仓库根目录下运行以下命令分别启动 host 和 react 子应用的静态服务：

```powershell
npx http-server ./host -p 5000 -a 127.0.0.1
npx http-server ./react-micro -p 5001 -a 127.0.0.1
```

或者使用 package.json 提供的脚本：

```powershell
# 启动 host
npm run serve:host

# 在另一个 PowerShell 窗口启动 React 子应用
npm run serve:react
```

然后在浏览器中打开 `http://localhost:5000/`（Host 页面）。Host 页面默认会把 iframe 指向 React 子应用（http://localhost:5001/），也可以通过侧边栏切换到 Angular 子应用（见下文）。

## Angular 子应用（快速上手）

仓库没有包含完整的 Angular 项目；下面给出快速创建步骤，便于你把 Angular 子应用运行在 `http://localhost:5002/` 并与 Host 集成：

1. 安装 Angular CLI（若未安装）：

```powershell
npm i -g @angular/cli
```

2. 新建 Angular 项目（在仓库外或在 `angular-micro` 目录中）：

```powershell
ng new angular-micro --routing=false --style=css
cd angular-micro
```

3. 修改 `angular.json` 或在启动时指定端口：

```powershell
ng serve --port 5002 --host 127.0.0.1
```

4. 在 Angular 子应用中实现与 Host 的通信：

在组件中使用 `window.parent.postMessage({...}, '*')` 发送消息；在 Host 中使用 `window.addEventListener('message', ...)` 接收。

示例（Angular 组件）：

```ts
// 在某个组件的方法里
window.parent.postMessage({ from: 'angular-micro', msg: 'ready' }, '*');
```

把 Angular 应用运行起来后，回到 Host（`http://localhost:5000/`），点击侧栏的“打开 Angular 子应用”即可将 iframe 切换到 `http://localhost:5002/`。

## 父子通信

示例中 React 子应用在加载时会发送一条 `{ from: 'react-micro', msg: 'ready' }` 到父窗口。Host 页面会在控制台打印收到的消息。同理，Angular 子应用可以使用相同的方式进行消息收发。

注意：生产环境中建议使用更严格的 targetOrigin 和消息校验来避免安全问题。

## 后续改进建议

- 将 React 子应用改为使用模块化打包（Webpack / Vite）并以 `window` 或自定义容器暴露生命周期接口（如 single-spa 风格）。
- 使用 shared runtime（依赖共享）或 module federation 优化资源重复下载。
- 使用 postMessage 时指定具体的 origin 并在接收端校验 message.origin。

如果你希望我直接为你创建一个完整的 Angular 子应用到 `angular-micro/` 目录（包含一个简单组件并能在端口 5002 运行），我可以继续创建并写好运行脚本。
 
已在仓库中添加一个轻量占位版 Angular 子应用目录 `angular-micro/`（无需构建即可运行），用于演示如何与 Host 通过 iframe + postMessage 交互。如果你需要我用 Angular CLI 完整生成一个真实的 Angular 项目并把它放到 `angular-micro/` 中，请回复让我继续（我会创建项目文件、并添加 `npm run serve:angular` 脚本）。

占位示例可直接用 http-server 运行：

```powershell
npm run serve:angular
```

这会把占位 Angular 页启动在 `http://localhost:5002/`，并可在 Host 的侧栏点击“打开 Angular 子应用”进行切换和测试。

## 使用仓库内完整 Angular CLI 项目

仓库同时包含了一个最小化的 Angular CLI 项目骨架在 `angular-micro/`，你可以在该目录安装依赖并运行真实的 `ng serve`：

1. 进入目录并安装依赖（可能需要一段时间）：

```powershell
cd angular-micro
npm install
```

2. 使用本地 Angular CLI 启动（package.json 的 `start` 脚本使用 `ng serve --port 5002 --host 127.0.0.1`）：

```powershell
npm start
```

或使用 npx 调用本地 cli：

```powershell
npx ng serve --port 5002 --host 127.0.0.1
```

启动后，Angular 应用会在 `http://localhost:5002/` 提供服务；回到 Host 页面点击侧栏“打开 Angular 子应用”进行测试。

注意：若你没有全局安装 `@angular/cli`，使用 `npx ng` 或 `npm start`（本项目的 devDependencies 中包含 `@angular/cli`）都可以启动本地 CLI。


*** 完成 ***
