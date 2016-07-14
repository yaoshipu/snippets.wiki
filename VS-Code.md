## 1. VS code home

https://code.visualstudio.com/

## 2. Extensions

[Market Place](https://marketplace.visualstudio.com/VSCode)

[Extension 101](https://code.visualstudio.com/docs/editor/extension-gallery)

### 2.1 Featured extensions

[Go](https://marketplace.visualstudio.com/items?itemName=lukehoban.Go) `ext install Go` 

[Beautify javascript, JSON, CSS, Sass, and HTML](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify) `ext install beautify`

### 2.2 Configure Go extension

#### 2.2.1 Install Go tools

You can follow [instructions in tools section](https://marketplace.visualstudio.com/items?itemName=lukehoban.Go) to install go tools 

OR you can install binaries from using commands below:

```
bash <(curl -s https://raw.githubusercontent.com/yaoshipu/snippets/master/scripts/install-go-tools.sh)
```

#### 2.2.2 Set GOPATH

You can create you own workspace setting to save GOPATH

How? **Code -> Preferences -> Workspace Settings**

```
// Place your settings in this file to overwrite default and user settings.
{
    "go.goroot": "/usr/local/golang/go",
    "go.gopath": "/Users/shipu/Workspace/qperf/webpagetest:/Users/shipu/Workspace/base/qiniu:/Users/shipu/Workspace/base/docs:/Users/shipu/Workspace/base/com:/Users/shipu/Workspace/base/biz:/Users/shipu/Workspace/base/portal:/Users/shipu/Workspace/base/cgo",
}
```