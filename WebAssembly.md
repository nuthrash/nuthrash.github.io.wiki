# Introduction
- GitHub Pages can use WebAssembly technology as static site backend.
- [WebAssembly](https://webassembly.org/)
- [WebAssembly Project on GitHub](https://github.com/webassembly)
- [瞭解 WebAssembly 的基礎使用方法](https://blog.techbridge.cc/2017/06/17/webassembly-js-future/)

![WebAssembly](https://blog.darkthread.net/Posts/files/Fig1_636776329023251655.png) <br />
    ==> source: [Blazor Part1](https://www.youtube.com/watch?v=PiJtEZYMxOc)

## Demo
- [wasm_test.html](https://nuthrash.github.io/test/wasm/wasm_test.html)
- Source from [Wasm Demo](https://github.com/guybedford/wasm-demo), by Guy Bedford.
    - [demo-wasm.html](https://nuthrash.github.io/test/wasm/wasm-demo/demo-wasm.html)
    - [demo-wasm-opt.html](https://nuthrash.github.io/test/wasm/wasm-demo/demo-wasm-opt.html)
    - [demo-wasm-coll.html](https://nuthrash.github.io/test/wasm/wasm-demo/demo-wasm-coll.html)

***
***

# Blazor
Blazor is a .NET environment for Web site. It has server side and client side(with ASP.NET Core, or Standalone). The standalone mode can be used on GitHub Pages site.
## Concepts and Reference
- [Blazor.org](https://blazor.org)
- [Blazor Official Documents](https://docs.microsoft.com/zh-tw/aspnet/core/blazor/?view=aspnetcore-3.0)
- [Blazor on GitHub Pages](https://docs.microsoft.com/zh-tw/aspnet/core/host-and-deploy/blazor/client-side?view=aspnetcore-3.0#github-pages)
- [Learn Blazor](https://learn-blazor.com/)
- [Awesome Blazor](https://github.com/AdrienTorris/awesome-blazor): A collection of awesome Blazor resources.
- [ASP.NET Blazor 關鍵報告](http://gelis-dotnet.blogspot.com/2019/03/aspnet-blazor.html): 2019/03/15, by gelis.
- [Blazor預覽筆記](https://blog.darkthread.net/blog/blazor-preview/): 2018/11/12, by DarkThread.
- Resources
    1. [C# 指南](https://docs.microsoft.com/zh-tw/dotnet/csharp/)
    2. [ASP.NET Core 的 Razor 語法參考](https://docs.microsoft.com/zh-tw/aspnet/core/mvc/views/razor?view=aspnetcore-3.0)
    3. [HTML](https://www.w3.org/html/)
    4. [ASP.NET Razor](https://www.w3schools.com/asp/razor_intro.asp): Razor is a markup syntax, and supports both C# and VB.
    5. [Using Blazor to Build a Client-Side Single-Page App with .NET Core](https://exceptionnotfound.net/using-blazor-to-build-a-client-side-single-page-app-with-net-core/)

### [Blazor 用戶端 (client side)](https://docs.microsoft.com/zh-tw/aspnet/core/blazor/?view=aspnetcore-3.0#blazor-client-side)

> Blazor 用戶端是單一頁面應用程式架構，用於使用 .NET 建置互動式用戶端 Web 應用程式。 Blazor 用戶端使用開放式 Web 標準，不需要轉譯外掛程式或程式碼。 Blazor 用戶端適用於所有新式網頁瀏覽器，包括行動瀏覽器。

> 在瀏覽器中使用 .NET 進行用戶端 Web 開發提供許多優點：
> - C# 語言：以 C# 撰寫而不是 JavaScript。
> - .NET 生態系統：利用現有的 .NET 程式庫生態系統。
> - 完整堆疊開發：共用伺服器和用戶端邏輯。
> - 速度與延展性：.NET 專為效能、可靠性和安全性設計。
> - 領先業界的工具：使用 Windows、Linux 和 macOS 版的 Visual Studio 保持生產力。
> - 穩定性與一致性：以常用的語言、架構和工具建置，不僅穩定、功能豐富，而且容易使用。

> 在網頁瀏覽器內執行 .NET 程式碼已可藉由 WebAssembly (縮寫為 wasm) 達成。 WebAssembly 是開放式的 Web 標準，在不含外掛程式的網頁瀏覽器中支援。 WebAssembly 是一種精簡的位元組程式碼格式，針對快速下載和最快執行速度而最佳化。

> WebAssembly 程式碼可以透過 JavaScript Interop 存取瀏覽器的完整功能。 在此同時，透過 WebAssembly 執行的 .NET 程式碼會在與 JavaScript 相同的受信任沙箱中執行，以防止對用戶端電腦執行惡意的動作。

> ![Blazor client side in browser](https://docs.microsoft.com/zh-tw/aspnet/core/blazor/index/_static/blazor-client-side.png?view=aspnetcore-3.0)

> 當 Blazor 用戶端應用程式建置好並在瀏覽器中執行時：
> - C# 程式碼檔案和 Razor 檔案會編譯成 .NET 組件。
> - 組件和 .NET 執行階段會下載至瀏覽器中。
> - Blazor 用戶端會啟動 .NET 執行階段，並設定執行階段以載入應用程式的組件。 Blazor 執行階段會透過 JavaScript Interop 處理文件物件模型 (DOM) 操作和瀏覽器 API 呼叫。

<br />

### Memo
#### Client Side on GitHub Pages
> **獨立部署**
> 若要處理 URL 重寫，請新增 _404.html_ 檔，以及處理將要求重新導向至 _index.html_ 頁面的指令碼。 如需社群所提供的範例實作，請參閱 [GitHub Pages 的單一頁面應用程式](http://spa-github-pages.rafrex.com/) (GitHub 上的 [rafrex/spa-github-pages](http://spa-github-pages.rafrex.com/))。 使用社群方法的範例可在 [GitHub 上的 blazor-demo/blazor-demo.github.io](https://github.com/blazor-demo/blazor-demo.github.io) ([即時網站](https://blazor-demo.github.io/)) 看到。

> 使用專案網站，而非組織網站時，請在 _index.html_ 中新增或更新 `<base>` 標籤。 將 `href` 屬性值設定為 GitHub 存放庫名稱，並在尾端加上斜線 (例如 `my-repository/`)。

#### Architecture

![ASP.NET Blazor Architecture](https://learn-blazor.com/images/getting-started/blazor-architecture.jpg) <br />
  ==> source:  Dr. Holger Schwichtenberg, www.TI-visions.de, CC BY-ND

![Blazor Apps](https://blog.darkthread.net/Posts/files/Fig2_636776329024161696.png) <br />
  ==> source: [Blazor Part1](https://www.youtube.com/watch?v=PiJtEZYMxOc). The ".cshtml" shall be renamed to ".razor"(RAZOR Page???) for .NET Core 3 after.

***

## MYSELF...
Got some successful situations... 
1. [GitHub 上的 blazor-demo/blazor-demo.github.io](https://github.com/blazor-demo/blazor-demo.github.io)
    - It shall be placed on the root path of my site on GitHubs Pages. IT IS OK!
    - When I place the cloned project files to [test/blazor/demo1](https://nuthrash.github.io/test/blazor/demo1/) path, it would raise `Uncaught (in promise) Error: RuntimeError: memory access out of bounds` even after I had modified some path of .js and .html from abs. path to relative path style from `"/_framework/"` and `"/_bin"` to `"_framework/"` and `"_bin/"`, then add a line `<base href="./" />` to index.html.
2. Blazor projects created by VS2019 + old (2018) Blazor template
    - [Minimal1](https://nuthrash.github.io/test/blazor/min1/)
        - Modified "_framwork" and "_bin" folder names to "framework" and "bin".
3. Blazor projects created by dotnet CLI(.NET Core 3 preview 5)
    - [BlazorStandAlone1 created by old CLI template](https://nuthrash.github.io/test/blazor/sa1/)
        - Modified "_framwork" and "_bin" folder names to "framework" and "bin".
    - [BlazorStandAlone2 created by .NET Code 3 preview 5 CLI template](https://nuthrash.github.io/test/blazor/sa2/)
        - Modified "_framwork" and "_bin" folder names to "framework" and "bin".
    - [BlazorStandAlone3 created by .NET Code 3 preview 5 CLI template](https://nuthrash.github.io/test/blazor/sa3/)
        - Non-modified "_framwork" and "_bin" folder names.
4. NOTES
    1. DO NOT place extra "index.html" to the end of browser location path like "https://nuthrash.github.io/test/blazor/demo1/index.html", otherwise the blazor runtime would always complain it cannot find "/index.html" module. The default Blazor Router would handle "/" path, so the correct path shall like "https://nuthrash.github.io/test/blazor/demo1/". Of cause, you can add youself code to handle "/index.html" path.
    2. Jekyll theme system is default applied to GitHub Pages. It has some limitations, the most important is it would default **ignore '_'(underline) prefix files and directories**!!! Some fix resolutions are:  
        - Put an empty file ".nojekyll" in root path to disable Jekyll!
        - Or, add file and directory names to `include: ` line in __config.yml_. Refer to [Configuration Options](https://jekyllrb.com/docs/configuration/options/).
            - I have took this resolution!
    3. Add 404.html to handle redirect command. It seems need be placed on root path.
    4. Add SPA script to handle redirect command before blazor.webassembly.js loading procedure.

### Error Messages
Record some error messages when I test Blazor projects.  

#### [blazor-demo](https://github.com/blazor-demo/blazor-demo.github.io) on my GitHub Pages
1. tested by Chrome  

<pre><code>
Uncaught (in promise) Error: RuntimeError: memory access out of bounds
    at Blazor.Host.min.js:285
(anonymous) @ Blazor.Host.min.js:285
Promise.catch (async)
(anonymous) @ Blazor.Host.min.js:284
t @ Blazor.Host.min.js:10
(anonymous) @ Blazor.Host.min.js:38
(anonymous) @ Blazor.Host.min.js:40
</code></pre>  
The "Blazor.Host.min.js" is well-formatted with line ident.

#### Blazor projects created by dotnet CLI and VS2019 + Blazor template
1. test by Chrome
<pre><code>
WASM: System.InvalidOperationException: 'Router' cannot find any component with a route for '/index.html', and no fallback is defined.
d.printErr @ blazor.webassembly.js:1798
put_char @ mono.js:1263
write @ mono.js:1182
write @ mono.js:3377
___syscall4 @ mono.js:5942
wasm-function[489] @ wasm-0000006e-489:20
wasm-function[4475] @ wasm-0000006e-4475:54
...
wasm-function[6033] @ wasm-0000006e-6033:19
Module._mono_wasm_invoke_method @ mono.js:9785
callMethod @ blazor.webassembly.js:1907
callEntryPoint @ blazor.webassembly.js:1897
(anonymous) @ blazor.webassembly.js:1731
(anonymous) @ blazor.webassembly.js:1658
(anonymous) @ blazor.webassembly.js:1673
i @ blazor.webassembly.js:1563
Promise.then (async)
l @ blazor.webassembly.js:1578
i @ blazor.webassembly.js:1563
Promise.then (async)
l @ blazor.webassembly.js:1578
i @ blazor.webassembly.js:1563
Promise.then (async)
l @ blazor.webassembly.js:1578
(anonymous) @ blazor.webassembly.js:1580
r @ blazor.webassembly.js:1560
d @ blazor.webassembly.js:1690
(anonymous) @ blazor.webassembly.js:1738
n @ blazor.webassembly.js:11
(anonymous) @ blazor.webassembly.js:62
(anonymous) @ blazor.webassembly.js:64
</code></pre>
The "blazor.webassembly.js" and "mono.js" are well-formatted with line ident.

#### Firefox
1. It seems that my Firefox instance is installed too many plugins(such as NoScript, AdBlock, etc.), so it does unable to load any DLL from my site and https://blazor-demo.github.com ....
2. For a pure Firefox, everything is OK!