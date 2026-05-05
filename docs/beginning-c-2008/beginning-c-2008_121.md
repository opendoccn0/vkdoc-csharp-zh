# `IExtendedProcessor` 接口

`IExtendedProcessor` 接口不引用 `IProcessor`，并包含 `Process()` 方法。因此，不再有更多依赖关系，所有功能都必须使用 `IProcessor`。

> **注意：** 破坏向后兼容性是一个重大步骤，因为你的代码坚持认为某些代码已被破坏并需要修改。根据你破坏的内容，影响可能巨大也可能简单。然而，有时你确实需要破坏代码，当这样做时，请确保代码会非常响亮地“喊出”它已被破坏。

否则，你可能会遇到意外的错误。

现在我们已经更新了 `Bootstrap` 类并添加了 `IExtended` 接口，第 10 章中的所有示例将继续正常运行，并且我们可以实现频率解决方案。

## 实现频率解决方案

我们想要使用的解决方案是：读取文本，将文本转换为二进制对象，计算一些统计信息，最后写出文本。这个解决方案的有趣之处在于，其中部分代码已经编写完成。如果你还记得，在第 10 章中，有一个要求是将彩票抽奖结果转换为二进制形式。我们将借用那段代码来实现统计功能。

统计控制台应用程序（`FrequencyProcessor`）需要一个 `IExtendedProcessor` 的实现。以下是完整的实现代码：

```csharp
using System.IO;
using ReaderWriter;
using LottoLibrary;

namespace FrequencyProcessor
{
    class LottoTicketProcessor : IExtendedProcessor {
        List<Ticket> _tickets = new List<Ticket>();

        public string Process(string input) {
            TextReader reader = new StringReader(input);
            while (reader.Peek() != -1) {
                string lineOfText = reader.ReadLine();
                string[] splitUpText = lineOfText.Split(new char[] { ' ' });
                string[] dateSplit = splitUpText[0].Split('.');

                Ticket ticket =
                    new Ticket(
                        new DateTime(
                            int.Parse(dateSplit[0]),
                            int.Parse(dateSplit[1]),
                            int.Parse(dateSplit[2])),
                        new int[] {
                            int.Parse(splitUpText[1]),
                            int.Parse(splitUpText[2]),
                            int.Parse(splitUpText[3]),
                            int.Parse(splitUpText[4]),
                            int.Parse(splitUpText[5]),
                            int.Parse(splitUpText[6]) },
                        int.Parse(splitUpText[7]));

                _tickets.Add(ticket);
            }
            return "";
        }

        #region IExtendedProcessor Members

        public string Initialize() {
            return "";
        }

        int FrequencyOfANumber(int numberToSearch) {
            var query = from ticket in _tickets
                        where lst.Numbers[0] == numberToSearch
                           || lst.Numbers[1] == numberToSearch
                           || lst.Numbers[2] == numberToSearch
                           || lst.Numbers[3] == numberToSearch
                           || lst.Numbers[4] == numberToSearch
                           || lst.Numbers[5] == numberToSearch
                        select lst.Numbers;
            return query.Count();
        }

        public string Finalize() {
            StringBuilder builder = new StringBuilder();
            for (int c1 = 1; c1 < 46; c1++) {
                builder.Append("Number (" + c1 + ") Found (");
                int foundCount = 0;
                foundCount += FrequencyOfANumber(c1);
                builder.Append("" + foundCount + ")\n");
            }
            return builder.ToString();
        }

        #endregion
    }
}
```

现在让我们来研究一下这个实现是如何工作的。

## 借用代码解决另一个问题

被借用的代码是 `Process()` 方法的实现，以下为其简化形式：

```csharp
public string Process(string input) {
    TextReader reader = new StringReader(input);
    while (reader.Peek() != -1) {
        string lineOfText = reader.ReadLine();
        string[] splitUpText = lineOfText.Split(new char[] { ' ' });
        string[] dateSplit = splitUpText[0].Split('.');

        Ticket ticket =
            new Ticket(
                new DateTime(
                    int.Parse(dateSplit[0]),
                    // ... 已简化
                new int[] {
                    int.Parse(splitUpText[1]),
                    // ... 已简化
                    int.Parse(splitUpText[6]) },
                int.Parse(splitUpText[7]));

        _tickets.Add(ticket);
    }
    return "";
}
```

除了新增的 `_tickets.Add(ticket);` 这一行之外，这段代码与 `Text2Binary.Process()` 的实现完全相同。加粗的代码将彩票抽奖结果添加到已抽号码列表中。当票据对象被实例化后，它们就可以被添加到待查询和搜索的票据列表中。

## 代码复用



