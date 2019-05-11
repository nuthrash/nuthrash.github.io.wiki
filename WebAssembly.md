# Introduction
- GitHub Pages can use WebAssembly technology as static site backend.
- [WebAssembly](https://webassembly.org/)
- [WebAssembly Project on GitHub](https://github.com/webassembly)
- [瞭解 WebAssembly 的基礎使用方法](https://blog.techbridge.cc/2017/06/17/webassembly-js-future/)

## Demo
- [wasm_test.html](https://nuthrash.github.io/test/wasm/wasm_test.html)
- [demo-wasm.html](https://nuthrash.github.io/test/wasm/wasm-demo/demo-wasm.html)
- [demo-wasm-opt.html](https://nuthrash.github.io/test/wasm/wasm-demo/demo-wasm-opt.html)
- [demo-wasm-coll.html](https://nuthrash.github.io/test/wasm/wasm-demo/demo-wasm-coll.html)

***

# Blazor
Blazor is a .NET environment for Web site. It has server side and client side(with ASP.NET Core, or Standalone). The standalone mode can be used on GitHub Pages site.
## Concepts and Reference
- [Blazor.org](https://blazor.org)
- [Blazor Official Documents](https://docs.microsoft.com/zh-tw/aspnet/core/blazor/?view=aspnetcore-3.0)
- [Blazor on GitHub Pages](https://docs.microsoft.com/zh-tw/aspnet/core/host-and-deploy/blazor/client-side?view=aspnetcore-3.0#github-pages)
- Reference Resources
    1. [C# 指南](https://docs.microsoft.com/zh-tw/dotnet/csharp/)
    2. [ASP.NET Core 的 Razor 語法參考](https://docs.microsoft.com/zh-tw/aspnet/core/mvc/views/razor?view=aspnetcore-3.0)
    3. [HTML](https://www.w3.org/html/)

### [Blazor 用戶端 (client side)](https://docs.microsoft.com/zh-tw/aspnet/core/blazor/?view=aspnetcore-3.0#blazor-client-side)
Blazor 用戶端是單一頁面應用程式架構，用於使用 .NET 建置互動式用戶端 Web 應用程式。 Blazor 用戶端使用開放式 Web 標準，不需要轉譯外掛程式或程式碼。 Blazor 用戶端適用於所有新式網頁瀏覽器，包括行動瀏覽器。

在瀏覽器中使用 .NET 進行用戶端 Web 開發提供許多優點：
- C# 語言：以 C# 撰寫而不是 JavaScript。
- .NET 生態系統：利用現有的 .NET 程式庫生態系統。
- 完整堆疊開發：共用伺服器和用戶端邏輯。
- 速度與延展性：.NET 專為效能、可靠性和安全性設計。
- 領先業界的工具：使用 Windows、Linux 和 macOS 版的 Visual Studio 保持生產力。
- 穩定性與一致性：以常用的語言、架構和工具建置，不僅穩定、功能豐富，而且容易使用。

在網頁瀏覽器內執行 .NET 程式碼已可藉由 WebAssembly (縮寫為 wasm) 達成。 WebAssembly 是開放式的 Web 標準，在不含外掛程式的網頁瀏覽器中支援。 WebAssembly 是一種精簡的位元組程式碼格式，針對快速下載和最快執行速度而最佳化。

WebAssembly 程式碼可以透過 JavaScript Interop 存取瀏覽器的完整功能。 在此同時，透過 WebAssembly 執行的 .NET 程式碼會在與 JavaScript 相同的受信任沙箱中執行，以防止對用戶端電腦執行惡意的動作。

![Blazor client side in browser](https://docs.microsoft.com/zh-tw/aspnet/core/blazor/index/_static/blazor-client-side.png?view=aspnetcore-3.0)

當 Blazor 用戶端應用程式建置好並在瀏覽器中執行時：
- C# 程式碼檔案和 Razor 檔案會編譯成 .NET 組件。
- 組件和 .NET 執行階段會下載至瀏覽器中。
- Blazor 用戶端會啟動 .NET 執行階段，並設定執行階段以載入應用程式的組件。 Blazor 執行階段會透過 JavaScript Interop 處理文件物件模型 (DOM) 操作和瀏覽器 API 呼叫。

### Memo
1. GitHub Pages
> #### 獨立部署
> 若要處理 URL 重寫，請新增 _404.html_ 檔，以及處理將要求重新導向至 _index.html_ 頁面的指令碼。 如需社群所提供的範例實作，請參閱 [GitHub Pages 的單一頁面應用程式](http://spa-github-pages.rafrex.com/) (GitHub 上的 [rafrex/spa-github-pages](http://spa-github-pages.rafrex.com/))。 使用社群方法的範例可在 [GitHub 上的 blazor-demo/blazor-demo.github.io](https://github.com/blazor-demo/blazor-demo.github.io) ([即時網站](https://blazor-demo.github.io/)) 看到。

> 使用專案網站，而非組織網站時，請在 _index.html_ 中新增或更新 `<base>` 標籤。 將 `href` 屬性值設定為 GitHub 存放庫名稱，並在尾端加上斜線 (例如 `my-repository/`)。