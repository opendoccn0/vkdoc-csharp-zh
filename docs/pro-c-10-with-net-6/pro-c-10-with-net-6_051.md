# 每个 .NET Standard 版本定义一组通用 API

每个 .NET Standard 版本都定义了一组通用 API，所有 .NET 版本（`.NET`、`.NET Core`、`Xamarin` 等）都必须支持这些 API 才能符合该标准。例如，如果你将类库构建为 .NET Standard 2.0 项目，则它可以被 `.NET 4.61+` 和 `.NET Core 2.0+`（以及各种版本的 `Xamarin`、`Mono`、`通用 Windows 平台` 和 `Unity`）引用。

这意味着你可以将 .NET Framework 类库中的代码迁移到 .NET Standard 2.0 类库中，并且这些代码可以被 `.NET (Core)` 和 `.NET Framework` 应用程序共享。这比维护同一代码的重复副本（每个框架一个）要好得多。

现在来说说问题所在。每个 .NET Standard 版本都代表其支持框架的**最低公共分母**。这意味着版本越低，你在类库中能做的事情就越少。

虽然 `.NET Framework` 和 `.NET 6` 项目可以引用 .NET Standard 2.0 库，但你无法在 .NET Standard 2.0 库中使用大量的 `C# 8.0` 功能，也无法使用 `C# 9.0` 或更高版本的任何新功能。你必须使用 .NET Standard 2.1 才能获得完整的 `C# 8.0+` 支持。而 `.NET 4.8`（原始 .NET Framework 的最新/最终版本）仅支持到 .NET Standard 2.0。

对于在较新的应用程序（包括 `.NET Core 3.1` 及更早版本）中利用现有代码来说，这仍然是一个不错的机制，但并非万能灵药。随着框架（`.NET`、`Xamarin`、`Mono` 等）与 `.NET 6` 的统一，.NET Standard 的实用性正逐渐成为过去。

