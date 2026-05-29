# 13. 使用加密技术

在开发应用程序时，安全性是需要涵盖的重要部分。您需要关注数据隐私、用户真实性、数据传输安全以及数据不被泄露。

.NET Framework 为您提供了一种保护敏感数据的强大方法。它提供了多种算法，您可以在应用程序开发中使用。在本章中，我们将涵盖以下主题：

1. 密码学与密码分析
2. 加密与解密
3. 对称加密与非对称加密
4. 数字证书
5. 密钥管理
6. 代码访问安全
7. 哈希
8. 保护字符串数据

## 密码学

密码学一词由两个词组成：“crypto”意为加密或隐藏，“graphy”意为设计、书写或表示某物。

密码学涉及秘密通信的研究。它是将数据或消息隐藏为不可读形式的技术。

密码学主要用于通过不安全的通道发送数据，以便数据能够成功到达目的地。这是通过对数据执行加密来完成的。

### 加密

`Encrypt` 同样由两个单词构成：“en”意为“使……”，“crypt”意为“秘密、不可读或隐藏”。因此，`encrypt` 意为“使隐藏”或“使不可读”，而使其不可读的过程称为 `Encryption`（加密）。

加密是通过对明文执行某些算法，将其转换为不可读的密文形式的过程。

在古代，为了进行安全通信或通过不安全的信道向接收者发送消息，人们使用了密码学。具体做法是，发送方通过信使将经过编码（加密）的消息传递给接收方。接收方知晓编码模式，并根据双方为秘密通信而约定的模式或规则集，执行称为 `Cryptanalysis`（密码分析）的解码过程，以解读（解密）消息。

用于加密的规则集或算法为接收方和发送方所共知。这套规则或算法应对他人保密，或者你也可以使用一种公开的方式，借助一个密钥（类似于密码）来发送消息，而该密钥必须保密。算法所使用的密钥控制着加密过程。

**信息**

`Plain Text`（明文）是人类可读的消息或数据，而 `cipher text`（密文）则是经过加密的文本（无意义、不可读）。

### 密码分析

`Decrypt` 同样由两个单词构成：“de”意为“移除、相反或转换”，“crypt”意为“隐藏或不可读”，因此 `decrypt` 意为“转换隐藏或不可读的消息”，而将密文转换为明文的过程称为 `Decryption`（解密）。

### 图示说明

通用加密和解密过程的图示如下：

![A430224_1_En_13_Fig1_HTML.jpg](img/A430224_1_En_13_Fig1_HTML.jpg)

**图 13-1.** 加密与解密过程示意图

**信息**

`Cryptography`（密码学）是研究加密与解密的艺术或学科。

## 加密类型

根据两种不同的应用场景，加密有两种类型，各有其适用性。它们是：

1. 对称加密
2. 非对称加密

### 对称加密

对称加密是一种将密钥随数据一同发送，以便用户能用同一密钥解密数据的加密方式。它也被称为共享密钥加密。

数据因对称加密而安全，但由于密钥也随数据一同传输，因此数据必须发送给授权人员。一旦数据落入未经授权者手中，数据就会泄露，因为接收者可以用收到的密钥解密数据。

对称加密的算法工作原理如下：待加密的数据被转换为密文块，每个块都有特定的大小来容纳加密数据。这被称为密文块链接。当数据大于块的大小时，数据会被分割成多个块。块的大小取决于所使用的算法。

第一个块包含某个随机值（称为 `Initialization Vector (IV)`，初始化向量）和加密密钥的加密结果，下一个块包含前一个块与密钥的加密结果，以此类推。如果最后一个块的大小小于其容纳的数据量，则该块会被填充。对称算法比非对称算法快，适用于大量数据。

`.NET Framework` 提供了五种不同的对称算法可供使用。

**表 13-1.** 对称算法

| 算法 | 描述 |
| --- | --- |
| `Aes` | `Aes`（高级加密标准）是一种对称算法。它专为软件和硬件设计。支持 128 位数据以及 128、192、256 位密钥。 |
| `DES` | `DES`（数据加密标准）是由美国国家标准与技术研究院（NIST）发布的一种对称算法。 |
| `RC2` | `RC2`（Ron's Code 或 Rivest Cipher），也称为 `ARC2`，是由 Ron Rivest 设计的一种对称算法。 |
| `Rijndael` | `Rijndael` 是被美国国家安全局（NSA）选为高级加密标准（AES）的对称算法。 |
| `TripleDes` | `TripleDes`，也称为 `3DES`（三重数据加密标准），对每个数据块应用三次 `DES` 算法。 |

这些对称算法在 `.NET` 中定义，其类可以在 `System.Security.Cryptography` 中找到。

例如，我们有一个秘密数据：“Secret Message”，并希望对其进行加密。你可以使用上述任何一种算法（类）。清单 13-1 展示了如何执行对称加密。

**代码片段**

```
//指定数据
string plainData = "Secret Message";
//转换为字节数组
byte[] plainDataInBytes = Encoding.UTF8.GetBytes(plainData);
//创建一个用于执行对称加密的默认密码学对象
SymmetricAlgorithm symmetricAlgo = SymmetricAlgorithm.Create();
//使用密钥和 IV（可选）创建加密器
ICryptoTransform encryptor = symmetricAlgo.CreateEncryptor(symmetricAlgo.Key, symmetricAlgo.IV);
byte[] cipherDataInBytes = encryptor.TransformFinalBlock(plainDataInBytes, 0, plainDataInBytes.Length);
//将加密数据的字节转换为字符串
string cipherData = Encoding.UTF8.GetString(cipherDataInBytes);
Console.WriteLine("加密后的数据是: "+ cipherData);
```

**清单 13-1.** 对称加密

**信息**

解密时使用的算法和密钥必须与加密时相同。

数据必须是字节形式，因为 `System.Security.Cryptography` 是对数据的字节进行加密。

`SymmetricAlgorithm` 类是各种对称算法（`Aes`、`DES` 等）的抽象类。你可以使用其 `Create` 方法来创建默认的密码学对象。默认情况下，它使用 `RijndaelManaged` 算法（`Rijndael` 算法的托管版本）。你可以在 `Create` 方法中指定任何对称算法的名称，或者直接创建它们的实例。

指定算法后，你需要指定密钥和 `IV`（均为可选），然后创建加密器。`TransformFinalBlock` 用于将字节形式的数据转换为密文。

**信息**

每次执行加密时，生成的密文都会发生变化。

清单 13-2 展示了如何解密数据。

**代码片段**

```
//创建一个用于执行对称加密的默认密码学对象
SymmetricAlgorithm symmetricAlgo = SymmetricAlgorithm.Create();
ICryptoTransform decryptor = symmetricAlgo.CreateDecryptor(symmetricAlgo.Key,symmetricAlgo.IV);
byte[] plainDataInBytes = decryptor.TransformFinalBlock(cipherDataInBytes, 0, cipherDataInBytes.Length);
string plainData= Encoding.UTF8.GetString(plainDataInBytes);
Console.WriteLine("解密后的数据是: " + plainData);
```

**清单 13-2.** 对称解密

要解密数据，请创建解密器，并对密文调用相同的函数（`TransformFinalBlock`）。

输出结果将如下所示：

![A430224_1_En_13_Fig2_HTML.jpg](img/A430224_1_En_13_Fig2_HTML.jpg)

**图 13-2.** 输出结果

### 非对称加密

非对称加密使用一对密钥而非单个密钥进行加密。这两个密钥在数学上相互关联。其中一个密钥称为**公钥**，另一个称为**私钥**。你使用其中一个密钥加密数据，并使用另一个密钥解密数据。另一个密钥必须是你生成的密钥对中的那个。使用这些密钥进行的加密操作是可互换的。例如，如果 `key1` 加密了数据，那么 `key2` 可以解密它；如果 `key2` 加密了数据，那么 `key1` 可以解密它。这是因为其中一个密钥可以分发给所有人，而另一个必须保密。

数据使用接收者的公钥进行加密，并且只能由特定接收者的私钥解密，因为只有该用户才能访问私钥。

公钥随数据一起传输，而私钥则由接收方保管。

非对称加密避免了共享加密密钥，因此它比对称密钥更安全。但另一方面，它比对称加密速度慢。

.NET Framework 提供了几种非对称算法供使用。

**表 13-2.** 非对称算法

| 算法 | 描述 |
| --- | --- |
| `RSA` | `RSA` 是一种现代计算机常用的非对称算法。 |
| `DSA` | `DSA`（数字签名算法），由 NIST 制定，是一种为数据完整性创建数字签名的标准。 |
| `ECDsa` | `ECDsa`（椭圆曲线数字签名）提供了`DSA`的一种变体。 |
| `ECDiffieHellman` | 提供了 ECDH 实现必须支持的一组基本操作。 |

这些非对称算法在 .NET 中定义，其类可以在 `System.Security.Cryptography` 中找到。

沿用上面对称加密中的示例，并执行所提供的任意一种非对称加密算法，以展示其工作原理。

清单 13-3 展示了如何生成用于`DSA`非对称加密的密钥。

```
//创建非对称算法对象
RSACryptoServiceProvider rsa = new RSACryptoServiceProvider();
//将密钥信息保存到 RSAParameters 结构中
RSAParameters RSAKeyInfo = rsa.ExportParameters(false);
//生成两个密钥（公钥和私钥）
string publicKey = rsa.ToXmlString(false);
string privateKey = rsa.ToXmlString(true);
清单 13-3.
DSA 非对称加密
```

`ToXmlString` 方法根据布尔值返回公钥或私钥。要生成私钥，请将值设为 `true`；对于公钥，该值应为 `false`。

现在我们有了非对称算法的两个相互关联的密钥。如果 A 想要向 B 发送数据，那么双方都应该了解用于它们之间通信的模式或密钥。

接收方（B）应拥有用于解密的私钥，而发送方（A）将使用公钥加密数据。传输到 B 的数据只能使用与（用于加密的）公钥一起生成的私钥来解密。

清单 13-4 展示了如何使用可用或获取的公钥加密数据，并使用私钥解密数据。

```
RSACryptoServiceProvider rsa = new RSACryptoServiceProvider();
//加密代码（发送方）
//要加密的数据
string data = "Secret Message";
//转换为字节
byte[] dataInBytes = Encoding.UTF8.GetBytes(data);
//指定从接收方获取的公钥
rsa.FromXmlString(publicKey);
//使用 Encrypt 方法进行加密
byte[] encryptedDataInBytes = rsa.Encrypt(dataInBytes, true);
//将加密数据的字节转换为字符串
string encryptedData = Encoding.UTF8.GetString(encryptedDataInBytes);
Console.WriteLine("\n 加密后的数据是: "+ encryptedData);
//解密代码（接收方）
//指定私钥
rsa.FromXmlString(privateKey);
//使用 Decrypt 方法进行解密
byte[] decryptedDataInBytes= rsa.Decrypt(encryptedDataInBytes, true);
//将解密数据的字节转换为字符串
string decryptedData = Encoding.UTF8.GetString(decryptedDataInBytes);
Console.WriteLine("解密后的数据是: "+ decryptedData);
清单 13-4.
使用公钥和私钥加密和解密数据
```

你可以使用私钥（代替公钥）进行加密，并使用公钥进行解密。其中一个密钥可以公开，另一个必须保密。

> **信息**
> 结合使用对称算法和非对称算法可以更安全，并帮助你传输更大量的数据。

## 实现密钥管理

用于加密的密钥管理是密码学过程中的一个重要部分。在对称算法中，需要生成一个密钥和一个 IV。密钥必须保密，并且只有接收方知道，这样其他人就无法解密数据。非对称算法需要创建两个密钥，其中一个应为公钥，另一个必须为私钥。

### 对称密钥

在对称算法中，密钥必须是私有的，而 IV 则没有强制要求。清单 13-5 展示了如何创建对称密钥和 IV。

```
SymmetricAlgorithm symmetric = SymmetricAlgorithm.Create();
symmetric.GenerateIV();
symmetric.GenerateKey();
清单 13-5.
创建对称密钥和 IV
```

### 非对称密钥

当创建非对称算法的实例时，会生成一对公钥和私钥。`ToXmlString` 方法以 XML 形式返回密钥，而 `ExportParameters` 返回包含密钥信息的 `RSAParameters`。

私钥应安全存储，以防止未经授权的人员窃取。为此，你应该使用密钥容器来管理私钥。

清单 13-6 展示了如何将私钥存储在密钥容器中。

```
//创建容器
CspParameters parameter = new CspParameters();
parameter.KeyContainerName = "KeyContainer";
//创建非对称算法对象
RSACryptoServiceProvider rsa = new RSACryptoServiceProvider(parameter);
//将密钥信息保存到 RSAParameters 结构中
RSAParameters RSAKeyInfo = rsa.ExportParameters(false);
string privateKey = rsa.ToXmlString(true);
Console.WriteLine("密钥已存储在容器中"+ privateKey);
清单 13-6.
将私钥存储在密钥容器中
```

清单 13-7 展示了如何从密钥容器中删除密钥。

```
//创建容器
CspParameters parameter = new CspParameters();
parameter.KeyContainerName = 设置用于存储密钥的那个密钥容器的名称;
//创建非对称算法对象
RSACryptoServiceProvider rsa = new RSACryptoServiceProvider(parameter);
//将密钥信息保存到 RSAParameters 结构中
RSAParameters RSAKeyInfo = rsa.ExportParameters(false);
rsa.PersistKeyInCsp = false;
rsa.Clear();
Console.WriteLine("密钥已删除");
清单 13-7.
从密钥容器中删除密钥
```

你也可以从容器中读取密钥。

## 加密流

流在第 10 章中介绍。对通过流传输的数据进行加密以保护隐私和完整性同样重要。

C# 提供了一个 `CryptoStream` 类，用于加密通过流传输的数据。

清单 13-8 展示了如何加密数据。

```
string message = "SECRET MESSAGE";
SymmetricAlgorithm symmetric = SymmetricAlgorithm.Create();
ICryptoTransform encryptor = symmetric.CreateEncryptor(symmetric.Key, symmetric.IV);
MemoryStream memoryStream = new MemoryStream();
//crptoStream 知道加密器和要写入数据的流
CryptoStream crptoStream = new CryptoStream(memoryStream, encryptor, CryptoStreamMode.Write);
//writer 持有 cryptoStream 的引用（要加密什么以及在哪里加密）
using (StreamWriter streamWriter = new StreamWriter(crptoStream))
{
//将加密后的消息写入内存流
streamWriter.Write(message);
}
//关闭 cryptoStream
crptoStream.Close();
//关闭 memoryStream
memoryStream.Close();
清单 13-8.
加密流
```

清单 13-9 展示了如何解密数据。

```
ICryptoTransform decryptor = symmetric.CreateDecryptor(symmetric.Key, symmetric.IV);
MemoryStream memoryStream = new MemoryStream(CIPER_TEXT_HERE);
CryptoStream cryptoStream = new CryptoStream(memoryStream, decryptor, CryptoStreamMode.Read);
using (StreamReader streamReader = new StreamReader(cryptoStream))
{
    string decryptedData = streamReader.ReadToEnd();
}
```

清单 13-9. 解密流

## 使用 ProtectedData 类

无需担心使用加密算法（即对称或非对称），您仍然可以通过 `ProtectedData` 类来保护数据。

在 .NET 框架中，`ProtectedData` 类包含两个静态方法：

1. `Protect()`
2. `Unprotect()` 用于解密数据

`ProtectedData` 类是 `System.Security.Cryptography` 命名空间的一部分；要在项目中添加该命名空间，您必须在引用文件夹中添加 `System.Security` 程序集。

### Protect()

`Protect` 方法是 `ProtectedData` 类的静态方法；它用于加密数据。它包含以下方法签名：

- `userData`：包含要加密数据的字节数组。
- `optionalEntropy`：一个可选的字节数组，用于增加加密的复杂性，如果不需要额外复杂性则为 `null`。
- `scope`：接受 `DataProtectionScope` 枚举的值，指定加密的范围。

```csharp
public static byte[] Protect(byte[] userData, byte[] optionalEntropy, DataProtectionScope scope)
```

```csharp
string message = "Hello World";
//将数据转换为字节数组
byte[] userData = Encoding.UTF8.GetBytes(message);
//使用 ProtectedData.Protect 方法加密数据
byte[] encryptedDataInBytes = ProtectedData.Protect(userData, null, DataProtectionScope.CurrentUser);
string encryptedData = Encoding.UTF8.GetString(encryptedDataInBytes);
Console.WriteLine("加密后的数据是: " + encryptedData);
```

清单 13-10. 通过 Protect 方法加密

**说明**

字符串数据被转换为字节数组，然后 `Protect` 方法对其进行加密，而 `DataProtectionScope.CurrentUser` 指定只有当前用户可以解密加密后的数据。`DataProtectionScope` 是一个枚举。`CurrentUser` 表示只有当前用户可以加密数据，`LocalMachine` 表示本地机器的所有用户都可以加密数据。

### Unprotect

`Unprotect` 方法是 `ProtectedData` 类的静态方法；它用于解密加密后的数据。它包含以下方法签名：

- `userData`：包含要加密数据的字节数组。
- `optionalEntropy`：一个可选的字节数组，用于增加加密的复杂性，如果不需要额外复杂性则为 `null`。
- `scope`：接受 `DataProtectionScope` 枚举的值，指定加密的范围。

```csharp
public static byte[] Unprotect(byte[] userData, byte[] optionalEntropy, DataProtectionScope scope)
```

`Protect` 和 `Unprotect` 两个方法的方法签名相同。

```csharp
byte[] decryptedDataInBytes = ProtectedData.Unprotect(encryptedDataInBytes, null, DataProtectionScope.CurrentUser);
string decryptedData = Encoding.UTF8.GetString(decryptedDataInBytes);
Console.WriteLine("解密后的数据是: " + decryptedData);
```

清单 13-11. 通过 UnProtect 方法解密

**说明**

加密数据通过使用 `Unprotect` 方法进行解密；它接收已加密的数据（即 `encryptedDataInBytes`），然后对其进行解密。

## 管理和创建数字证书

数字证书使用哈希和非对称加密来向他人验证所有者（签名对象）的身份。证书的所有者同时拥有公钥和私钥。公钥用于加密发送的消息，而私钥用于解密；只有证书的所有者才能访问私钥来解密加密的消息。通过这种方式，数字证书保证了数据的完整性。

数字证书是公钥基础设施（PKI）的一部分。公钥基础设施是一个由数字证书、证书颁发机构和其他注册机构组成的系统，用于验证和认证每个参与方的有效性。

### 创建和安装证书

证书颁发机构（CA）是用于颁发证书的第三方工具。每个证书都包含一个公钥以及数据，例如，证书颁发给的主题、证书保持有效的有效期，以及颁发证书的颁发者信息。

我们将使用一个名为 `Makecert.exe` 的工具，它可以帮助我们创建 X.509 数字证书，该证书通常用于验证客户端和服务器、加密以及数字签名消息。

按照以下步骤创建数字证书：

1. 以管理员身份运行命令提示符。
2. 要创建数字证书，请输入以下命令：`makecert {证书名称}.cer`
3. `makecert myCert.cer`

上述命令将创建一个名为 `myCert.cer` 的证书文件。要使用生成的证书文件，您必须将其安装在您的机器上才能使用。证书存储是安装后存放证书的地方。

按照以下步骤创建并安装证书。

1. 以管理员身份运行命令提示符。
2. 要创建数字证书，请输入以下命令：`makecert {证书名称}.cer`

```cmd
makecert -n "CN=myCert" -sr currentuser -ss myCertStore
```

上述命令将创建并安装一个证书文件。

## 使用 System.Security 命名空间

`System.Security` 命名空间包含 .NET 代码访问安全框架的基本构建块。子命名空间 `System.Security.Permissions` 提供了代码访问安全性（CAS），它可以保护您的计算机免受恶意代码的侵害。

### 代码访问安全性（CAS）

.NET 框架中的 CLR 会强制执行安全限制以使用第三方资源。您必须请求权限才能访问和操作第三方工具受保护的资源。

在 C# 代码中指定 CAS 有两种方式：

1. 声明式
2. 命令式

### 声明式

在声明式方式中，我们使用属性来应用安全信息。

```csharp
[FileIOPermission(SecurityAction.Demand, AllLocalFiles = FileIOPermissionAccess.Read)]
public void MyDeclarativeCAS()
{
    // 方法体
}
```

清单 13-12. 声明式 CAS

### 命令式

在命令式方法中，我们显式地在代码中请求权限。

```csharp
FileIOPermission fp = new FileIOPermission(PermissionState.None);
fp.AllLocalFiles = FileIOPermissionAccess.Read;
fp.Demand();
```

`FileIOPermissionAccess.Read` 将显式允许只读文件访问。

## 哈希

哈希（执行哈希算法）是将数据转换为简短、固定长度的不可读形式的过程。此过程是不可逆的，即无法将哈希后的数据还原为原始数据。每次为特定数据生成哈希时，都会得到相同的输出（哈希形式）。它用于检查数据的完整性、字符串比较、数据真实性，以及最重要的安全用途——密码存储。与加密不同，哈希是一种单向过程。

C# 提供了多种哈希算法可供使用。表 13-3 显示了 `System.Security.Cryptography` 中提供的哈希算法。

| 算法 | 描述 |
| --- | --- |
| `SHA1` | `SHA1` 是一种加密哈希函数，生成 160 位的哈希值。 |
| `SHA256` | `SHA256` 是一种加密哈希函数，生成 256 位的哈希值。 |

# 加密哈希函数

| `SHA512` | `SHA512` 是一种加密哈希函数，生成 512 位的哈希值。 |
| `SHA384` | `SHA384` 是一种加密哈希函数，生成 384 位的哈希值。 |
| `RIPEMD160` | `RIPEMD`（RACE 完整性原语评估消息摘要）160 是一种加密哈希函数，性能与 `SHA1` 相似。 |

这些算法（类）在 .NET 中定义，可用于执行哈希操作。你可以使用上述任何一种哈希算法。我们在示例中使用 `SHA256` 来理解其执行方式。

例如，你有一个密码并希望将其存储在数据库中，这样即使有人窃取了数据库，黑客也无法知道密码，因为它会以不可读的形式存在。

以下展示了如何执行哈希操作。

```
//要哈希的密码
string password = "HelloWorld";
//将密码转换为字节
var passwordInBytes = Encoding.UTF8.GetBytes(password);
//创建 SHA512 对象
HashAlgorithm sha512 = SHA512.Create();
//生成哈希
byte[] hashInBytes = sha512.ComputeHash(passwordInBytes);
var hashedData = new StringBuilder();
foreach (var item in hashInBytes)
{
    hashedData.Append(item);
}
Console.WriteLine("哈希后的密码是：" + hashedData.ToString());
```

你可以将哈希后的密码保存到数据库中，或者通过将密码转换为哈希形式，并将其哈希值与已存储的该特定用户的哈希值进行比较，来验证登录用户。

此过程存在一个问题。每次发送请求或用户登录时，都会生成相同的哈希。因此，黑客可以通过通信渠道追踪流量，并得知每次数据传输时，密码/消息/哈希值都是相同的。于是，黑客可以在不知道其内容的情况下发送相同的值，并成功进入你的系统，这便构成了安全漏洞。

为了避免此类问题，加盐哈希就派上了用场。

## 加盐哈希

盐是一种非重复的随机数据，它与哈希值结合，使得每次生成的哈希值都是唯一的。

以下展示了如何执行加盐哈希。

```
//要哈希的密码
string password = "HelloWorld";
//生成盐（GUID 是全局唯一标识符）
Guid salt = Guid.NewGuid();
//将密码与随机值合并
string saltedPassword = password + salt;
//将密码转换为字节
var passwordInBytes = Encoding.UTF8.GetBytes(password + salt);
//创建 SHA512 对象
HashAlgorithm sha512 = SHA512.Create();
//生成哈希
byte[] hashInBytes = sha512.ComputeHash(passwordInBytes);
var hashedData = new StringBuilder();
foreach (var item in hashInBytes)
{
    hashedData.Append(item);
}
Console.WriteLine("唯一的哈希密码是：" + hashedData.ToString());
```

`NewGuid` 方法创建了一个全局唯一标识符，即每次代码运行时，它都会改变与密码拼接的值，从而生成不同的哈希；因此，加盐哈希可以保护你免受黑客的安全攻击。

C# 在每个实例上都提供了 `GetHashCode()` 方法来生成其哈希码，这通常用于字符串或值的比较。

> **提示**
> 使用 `GetHashCode()` 方法进行值比较，而不是直接比较值本身。

## 选择合适的算法

当你有多种算法可用于执行加密或哈希时，根据场景选择最佳算法非常重要。以下几点说明了不同常用算法在不同场景下的用法。

1. 当需要处理更敏感的数据时，应使用非对称加密而非对称加密。
2. 当涉及数据隐私的场景时，使用 `Aes`（对称算法）。
3. 当涉及数据完整性的场景时，使用 `HMACSHA256` 和 `HMACSHA512` 哈希算法。
4. 当涉及数字签名（Digital Signature）的场景时，使用 `ECDsa` 和 `RSA`。
5. 当需要生成随机数的场景时，使用 `RNGCryptoServiceProvider`。

> **信息**
> 你可以通过以下链接阅读更多关于此主题的内容：
> [`https://msdn.microsoft.com/en-us/library/0ss79b2x(v=vs.110).aspx`](https://msdn.microsoft.com/en-us/library/0ss79b2x(v=vs.110).aspx)

## 使用 `SecureString` 类

在处理密码或信用卡号等安全字符串（数据）时，我们通常使用 `string` 类或类型来存储或操作它们。这种做法并不恰当，因为 `string` 以纯文本形式存储数据，导致敏感数据容易受到攻击。`String` 类也是不可变的，每次更改都会在内存中留下副本，这些副本可能被泄露，因为垃圾回收器无法清除所有数据副本。

在这种情况下，C# 提供了 `SecureString` 类来处理敏感字符串。它位于 `System.Security` 命名空间中，能让字符串更安全。`SecureString` 会自动加密字符串并将其存储在特殊的内存位置。它是可变的，并实现了 `IDisposable` 接口；因此不存在数据多副本以及垃圾回收器无法清除所有副本的问题。当你完成对 `SecureString` 的操作后，可以使用 `IDisposable` 确保其内容从内存中移除。

`SecureString` 并不能完全保护数据安全，但能最大限度地降低数据泄露的风险。它逐字符处理字符串，而不是一次性处理整个字符串。必要时，你可以通过 `SecureString` 将字符串设置为只读加密状态。

清单 13-16 展示了如何使用 `SecureString` 类保护字符串。

代码片段

```
SecureString secureString = new SecureString();
Console.Write("请输入您的信用卡号：");
while (true)
{
    ConsoleKeyInfo enteredKey = Console.ReadKey(true);
    if (enteredKey.Key == ConsoleKey.Enter)
        break;
    secureString.AppendChar(enteredKey.KeyChar);
    Console.Write("#");
}
secureString.MakeReadOnly();
//使用完 SecureString 后，释放其内容，使其不再保留在内存中
secureString.Dispose();
```

清单 13-16. 使用 `SecureString` 类保护敏感数据

你还可以使用位于 `System.Runtime.InteropServices` 中的特殊类 `Marshal` 来读取（由 `SecureString` 加密的）字符串。读取加密字符串会将其解密并返回为普通字符串（纯文本），因此读取后必须从内存中清除该普通字符串；即使出现异常也应如此。因此，请将读取代码封装在 `try/catch/finally` 块中。

清单 13-17 展示了如何以纯文本形式读取字符串。

代码片段

```
IntPtr plainTextAsIntPtr = IntPtr.Zero;
try
{
    //解密字符串（作为 IntPtr）
    plainTextAsIntPtr = Marshal.SecureStringToGlobalAllocUnicode(secureString);
    Marshal.PtrToStringUni(plainTextAsIntPtr);
}
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    //此方法从内存中清除已解密的字符串
    Marshal.ZeroFreeGlobalAllocUnicode(plainTextAsIntPtr);
    Console.WriteLine("内存已清除。");
}
```

清单 13-17. 读取由 `SecureString` 保护的数据

`Marshal` 类提供了用于解密字符串的方法，以及用于从内存中清除解密字符串内容的方法。

`SecureStringToGlobalAllocUnicode()` 方法是静态的，用于读取安全字符串并返回包含值的内存地址（作为 `IntPtr` 指针）。该指针包含内存地址，并转换为该指针所包含（指向）的字符串（值）。

`ZeroFreeGlobalAllocUnicode()` 方法也是静态的，与 `SecureStringToGlobalAllocUnicode()` 方法配合使用，用于从内存中释放解密字符串的内容。`Marshal` 类还提供了其他读取安全字符串的方法，以及相应的从内存中释放解密内容的方法。你可以通过以下链接了解更多关于它们以及 `SecureString` 的信息：

[`https://msdn.microsoft.com/en-us/library/system.security.securestring(v=vs.110).aspx`](https://msdn.microsoft.com/en-us/library/system.security.securestring(v=vs.110).aspx)

## 总结

1. 加密是将纯文本转换为密文的过程。

2. 解密是将密文转换为纯文本的过程。

3. 对称加密使用一个密钥来加密和解密数据。

4. 非对称加密使用两个数学上关联的密钥：公钥和私钥。其中一个用于加密数据，另一个用于解密数据。

5. 数字证书用于验证作者的身份真实性。

6. 哈希是将数据转换为不可读的长格式的过程，且无法转换回原始数据。

## 代码挑战

### 挑战 1：开发一个简单的窗口表单应用程序并执行加盐哈希

创建一个简单的登录数据库表，用于存储用户名、哈希密码和 GUID 值（盐值）。使用连接层方法与数据库交互。制作两个表单：注册和登录。注册用户（密码应以哈希形式插入），然后成功登录用户。

## 实践考试题

### 问题 1

应用程序需要加密高度敏感的数据。应使用哪种算法？

1. DES

2. Aes

3. TripleDES

4. RC2

### 问题 2

你正在开发一个传输大量数据的应用程序。你需要确保数据完整性。应使用哪种算法？

1. RSA

2. HMACSHA256

3. Aes

4. RNGCryptoServiceProvider

### 问题 3

加盐哈希是通过以下哪种方式完成的？

1. 将数据与随机值合并并执行密码学操作。

2. 将数据与随机值合并并执行密码分析。

3. 将数据与随机值合并并执行加密。

4. 将数据与随机值合并并执行哈希。

### 答案

1. B

2. B

3. D