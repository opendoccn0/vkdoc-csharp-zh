# StringReader

`StringReader`是`System.IO`的一个类，用于从字符串中读取行。使用`StringReader`，我们可以通过`Read`或`ReadAsync`方法读取一个字符，并通过`ReadToEnd`或`ReadToEndAsync`方法读取整个字符串。该类型有助于通过面向流的接口访问字符串数据。

```csharp
using System;
using System.IO;
class Program
{
    static void Main(string[] args)
    {
        //'@' 是逐字字符串字面量。它会忽略转义序列
        string text = @"Hi I'm Ali Asad.
I can help you in C# Certification Exam.
I've helped many individuals like you in their exam prep.
I believe if we work together, you can become:
Microsoft Certified Professional & Specialist in C#";
        StringReader reader = new StringReader(text);
        int currentLine = 0;
        string line = "";
        //将字符串的每一行返回给 'line'
        while((line = reader.ReadLine())!= null)
        {
            Console.WriteLine("line{0}: {1}", ++currentLine, line);
        }
    }
}
//输出
Line1: Hi I'm Ali Asad.
Line2: I can help you in C# Certification Exam.
Line3: I've helped many individuals like you in their exam prep.
Line4: I believe if we work together, you can become:
Line5: Microsoft Certified Professional & Specialist in C#
```

清单 4-44.
使用 `StringReader` 逐行读取字符串