# 32. 介绍 Entity Framework Core

微软随 .NET Core 和 ASP.NET Core 一起发布了 Entity Framework Core。EF Core 是对 EF 的完全重写，充分利用了 .NET Core 的所有优点。然而，由于是重写，在 .NET Core 1.0 发布的时间线内没有时间重新创建 EF 6 中的所有功能。基于功能比较，第一个版本，简单来说，很弱。确实没有足够的功能使其成为可用于生产的产品。

这一切随着 EF Core 1.1 的发布而改变。该版本带来了 EF 6 的更多功能，并引入了新功能。虽然仍不完整，但它已经足够让 ASP.NET 开发者在实际项目中开始使用它。EF Core 2.0 带来了更多功能，提高了性能，并将用途扩展到 ASP.NET 之外。如果 EF Core 1.1 的功能不足以满足你的需求，那么 EF Core 2.0 很可能可以。

> **注意**
> 本章假定你具备 Entity Framework 6 的实用知识。如果不具备，请在继续之前先复习第 22 章。

本章的第一部分比较了 EF 6 和 EF Core 2 的功能。本章的其余部分展示了如何构建 `AutoLotDAL` 的 EF Core 2 版本，你将在接下来的两章（涵盖 ASP.NET Core 2）中使用它。

## 比较功能集