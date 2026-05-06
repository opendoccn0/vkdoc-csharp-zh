# 第 7 章 ■ 报表

`oISCRReportObject = ((ISCRReportObject)oFieldObject);`

////将字段添加到报表

`oReportClientDocument.ReportDefController.ReportObjectController.Add(oISCRReportObject, oSection, 0);`

}

你可以通过 `TextObjects` 的形式添加列标题。使用 `TextObjects` 是 Crystal Reports 对象模型中较不直观的部分之一。添加一个文本字段（如清单 7-22 所示）是一个相当复杂的过程，涉及多个对象——确切地说是五个——仅仅是为了在报表上显示一段文本。首先，你需要一个包含要显示文本的 `ParagraphTextElement` 对象，然后将其添加到一个 `ParagraphElements` 集合对象中。接着，将这个集合添加到 `Paragraph` 对象的 `ParagraphElements` 属性中，而该 `Paragraph` 对象再被添加到一个 `Paragraphs` 集合中。最后，将 `Paragraphs` 集合对象赋值给 `TextObject` 的 `Paragraphs` 属性。`TextObject` 是用于保存大小和位置设置的视觉元素。

**清单 7-22.** `AddTextField()` 方法

```
private void AddTextField(ISCDReportClientDocument oReportClientDocument, Section oSection,

FontColor oFontColor,

CrAlignmentEnum sAlignmentEnum,

string szText,

int iLeft,

int iTop,

int iWidth,

int iHeight)

{

TextObject oTextObject;

ISCRReportObject oISCRReportObject;

Paragraphs oParagraphs;

Paragraph oParagraph;

ParagraphElements oParagraphElements;

ParagraphTextElement oParagraphTextElement;

//实例化必要的对象

oTextObject = new TextObject();

oParagraphs = new Paragraphs();

oParagraph = new Paragraph();

oParagraphElements = new ParagraphElements();

oParagraphTextElement = new ParagraphTextElement();

//将显示的文本设置到 ParagraphTextElement 对象

oParagraphTextElement.Text = szText;

oParagraphTextElement.Kind = CrParagraphElementKindEnum.

crParagraphElementKindText;

//将 ParagraphTextElement 添加到 ParagraphElements 集合

oParagraphElements.Add(oParagraphTextElement);

//将 ParagraphElements 集合设置到 Paragraph 对象的 ParagraphElements

//属性，并设置文本对齐方式

oParagraph.ParagraphElements = oParagraphElements;

oParagraph.Alignment = sAlignmentEnum;

//将 Paragraph 对象添加到 Paragraphs 集合

oParagraphs.Add(oParagraph);

//通过将 Paragraphs 集合对象赋值给其 Paragraphs 属性来设置 TextObject。

//同时，设置大小和位置。

oTextObject.Kind = CrReportObjectKindEnum.crReportObjectKindText;

oTextObject.Paragraphs = oParagraphs;

oTextObject.Left = iLeft;

oTextObject.Top = iTop;

oTextObject.Width = iWidth;

oTextObject.Height = iHeight;

oTextObject.FontColor = oFontColor;

oISCRReportObject = ((ISCRReportObject) oTextObject);

//最后，将 TextObject 添加到报表

oReportClientDocument.ReportDefController.ReportObjectController.

Add(oISCRReportObject, oSection, -1);

}
```

你可以通过运行时添加节、组、公式和参数来进一步扩展此过程，从而生成完全根据你需求定制的数据驱动报表。

## SQL Server Reporting Services

SQL Server Reporting Services (SSRS) 已逐渐在报表编写市场中取得进展。如今，它已能与 Crystal Reports、Cognos 和 Actuate 等主要报表编写工具相抗衡。与 Crystal Reports 不同，SSRS 使用基于 XML 的 RDL 格式来存储其报表定义。因此，任何能够生成 ASCII 或操作 XML 的工具也都能生成 SSRS 报表。

### 使用 RDL

RDL 可能相当冗长。仅生成一个显示姓氏和名字的报表就需要大约 483 行 RDL。

清单 7-23 展示了此报表 RDL 的一小段。



