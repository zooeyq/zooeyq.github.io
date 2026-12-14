---
title: 开启 WireGuard 后，Edge 的必应搜索为什么跳到了首页？
date: 2026-11-01
tags: [Edge, Bing, WireGuard, HTTP]
categories: [踩坑记录]
---

今天开启 WireGuard 后，我在 Edge 地址栏输入 `idea`，浏览器却没有直接显示搜索结果，而是打开了必应首页。搜索框里已经填好了 `idea`，但我还需要再点一次搜索。

关闭 WireGuard 后，同样的操作又正常了。最后通过对比搜索地址和查看 HTTP 响应头，我发现：**当时访问中国域名的搜索地址，会收到一个丢失 `/search` 路径的重定向，浏览器因此进入了首页。**

这篇文章记录我的排查过程，以及通过自定义搜索地址绕过问题的方法。

<!-- more -->

## 一开始遇到了什么

当时我使用的是 Windows 上的 Edge。开启 WireGuard 后，地址栏搜索会跳回必应首页，但直接打开下面的地址，可以正常显示搜索结果：

```text
https://www.bing.com/search?q=idea
```

在必应网页的搜索框中提交关键词，也可以正常搜索。换成 InPrivate 窗口后，地址栏搜索的问题仍然存在。

所以，搜索服务并没有完全失效。无痕窗口也能复现，让普通窗口的 Cookie 和登录状态不再是首要怀疑对象。不过，这一步还不足以确定原因。

当时页面还出现了日文。页面语言可能与地区设置或出口网络有关，但现有测试没有证明，语言变化与跳回首页一定是同一个问题。

## 两个域名的表现不一样

接着，我分别测试了两个地址：

```text
https://www.bing.com/search?q=idea
https://cn.bing.com/search?q=idea
```

两个地址都有 `/search` 路径和 `q=idea` 参数，区别只是域名。

| 网络状态 | 请求地址 | 当时的结果 |
| --- | --- | --- |
| 开启 WireGuard | `www.bing.com/search?q=idea` | 正常显示搜索结果 |
| 开启 WireGuard | `cn.bing.com/search?q=idea` | 跳到 `www.bing.com` 首页 |
| 关闭 WireGuard | `cn.bing.com/search?q=idea` | 正常显示搜索结果 |

关闭 WireGuard 时，中国域名的搜索地址最终是：

```text
https://cn.bing.com/search?q=idea&mkt=zh-CN
```

开启后，浏览器里却出现了类似这样的地址，下面省略了部分追踪参数：

```text
https://www.bing.com/?q=idea&mkt=zh-CN&rdr=1&rdrig=…
```

关键变化是：**搜索词还在，但 `/search` 不见了。**

`q=idea` 只是查询参数。它还在，并不代表浏览器打开的一定是搜索结果页。这次目标地址的路径是 `/`，实际显示的也是首页。

## 用 PowerShell 查看是谁发起了跳转

为了进一步确认，我保持 WireGuard 开启，在 Windows PowerShell 中运行：

```powershell
curl.exe -sS -L -D - -o NUL --max-time 30 "https://cn.bing.com/search?q=idea"
```

这里使用 `curl.exe`，明确调用 curl 程序。几个参数的作用如下：

| 参数 | 作用 |
| --- | --- |
| `-sS` | 隐藏进度条，同时保留错误信息 |
| `-L` | 跟随服务器返回的重定向 |
| `-D -` | 将响应头输出到终端 |
| `-o NUL` | 丢弃网页正文，只观察响应头 |
| `--max-time 30` | 将整个请求的最长耗时限制为 30 秒 |

输出中最关键的部分是：

```http
HTTP/1.1 301 Moved Permanently
Location: https://www.bing.com/?q=idea&mkt=zh-CN
```

随后，curl 跟随这个地址，收到了 `200 OK`。

`301 Moved Permanently` 表示永久重定向，`Location` 指定下一步要访问的地址。这里请求的是 `cn.bing.com/search`，返回的目标却是 `www.bing.com/`，没有保留搜索路径。

所以，这次跳转发生在 **HTTP 重定向阶段**，不需要等待网页 JavaScript 执行。后面的 `200 OK` 只能说明目标页面成功返回，不能说明搜索结果正常显示。

curl 没有使用 Edge 的地址栏搜索模板，也没有携带浏览器原来的 Cookie，却仍然复现了相同现象。因此，Edge 的额外搜索参数和原有 Cookie，都不是复现这次异常的必要条件。

## Edge 原来的搜索模板有什么关系

当时，Edge 内置必应的搜索模板是：

```text
{bing:cnBaseURL}search?q=%s&{bing:cvid}{bing:msb}{google:assistedQueryStats}
```

它不是一个已经生成的完整网址。`%s` 代表搜索词，其他花括号内容由浏览器处理。不能只因为模板里出现了 `google:`，就判断请求经过了 Google。

原模板本身包含 `search`。所以，不能把问题简单理解成 Edge 一开始就没有写搜索路径。前面的 curl 测试已经说明：即使手动请求带有正确路径的中国域名地址，重定向目标也可能变成首页。

不过，我没有拿到 Edge 地址栏搜索时第一条请求的完整记录，因此不能只凭 `{bing:cnBaseURL}` 的名字，就断言它实际展开成了哪个域名。已经验证的是：中国域名的异常可以单独复现，而固定使用测试正常的国际域名搜索地址，可以绕过这次问题。

## 我的处理方法：添加 Bing 直搜

我在 Edge 中新增了一个搜索引擎，直接使用测试正常的搜索地址。

先在地址栏打开：

```text
edge://settings/searchEngines
```

找到添加搜索引擎的入口，填写：

| 设置项 | 填写内容 |
| --- | --- |
| 搜索引擎 | Bing直搜 |
| 快捷方式或关键字 | bing |
| URL（用 %s 代替查询） | `https://www.bing.com/search?q=%s` |

保存后，点击这一项右侧的三个点，选择“设为默认值”。不同版本的设置入口和文字可能略有不同，也可以在设置里搜索“管理搜索引擎”或“地址栏和搜索”。

改完后，保持 WireGuard 开启，再从地址栏搜索 `idea`，这次就直接进入了搜索结果页。

这个方法仍然使用微软的 Bing 服务。它固定请求 `www.bing.com/search`，绕过了当时中国域名到国际域名的异常跳转。

它没有修复服务器的重定向规则。以后手动打开 `cn.bing.com` 的搜索链接，仍然可能遇到相同现象。

## 设为默认值会影响搜索吗

按照当时的测试，普通网页搜索可以正常使用。`%s` 会由浏览器替换成输入的关键词，并通过 `q` 参数交给 Bing。

不过，自定义搜索项不一定具有与内置项完全相同的搜索建议和浏览器联动。微软的帮助文档也提到，内置 Bing 会提供一些增强搜索体验。因此，我不能保证手动新增一项后，所有附加功能都保持一致。

搜索结果还可能受到地区、语言、登录状态和出口网络等因素影响。使用国际域名，也不能保证得到与原来中国版 Bing 完全一致的结果。如果页面语言不符合习惯，还需要单独检查 Bing 的语言和地区设置。

## 目前能确定什么，还不能确定什么

这次已经确认的是：在当时的 WireGuard 网络环境下，`cn.bing.com/search` 返回了 `301`，目标地址丢失 `/search`，最终打开首页；关闭 WireGuard 后，同一个中国域名搜索地址恢复正常。

但 Bing 为什么返回这样的地址，目前还不能确定。网络出口变化可能影响地区判断、DNS 解析或实际访问的服务节点，这些都需要进一步做对照测试。仅凭“开启 WireGuard 后出现问题”，还不足以认定 WireGuard 协议本身存在故障。

我也没有找到足以解释这次具体跳转的微软正式故障说明。下面的官方文档可以说明默认搜索引擎和搜索 URL 模板的用法，但它们没有解释这次异常重定向的内部原因。

## 参考资料

- [微软：更改 Edge 的默认搜索引擎](https://support.microsoft.com/en-us/edge/change-your-default-search-engine-in-microsoft-edge)
- [微软：默认搜索 URL 策略文档](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/DefaultSearchProviderSearchURL)

策略文档描述的是企业策略配置，其中使用 `{searchTerms}` 作为关键词占位符；本文在 Edge 手动添加搜索引擎时，按设置界面的要求填写 `%s`。这里不需要修改注册表或组策略。
