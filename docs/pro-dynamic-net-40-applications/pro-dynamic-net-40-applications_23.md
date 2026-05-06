# 排版后的内容

当您在运行时实例化一个控件时，其对应表列的名称可以分配给`Tag`属性，或者通过子类化控件添加的自定义属性。通过根据每个控件的对象类型选择其值，您可以将它们与列名匹配，并使用`StringBuilder`对象创建一系列`UPDATE`和`INSERT`语句。清单 8-4 展示了如何实现这一点。

**清单 8-4. 创建`INSERT`和`UPDATE`语句**

```csharp
StringBuilder oUPDATE = new StringBuilder();
StringBuilder oINSERT = new StringBuilder();
StringBuilder oINSERTColumns = new StringBuilder();
StringBuilder oINSERTValues = new StringBuilder();
int iPrimaryKeyID = 12;
string szTag = this.Tag.ToString();

oINSERT.AppendFormat("INSERT INTO {0} (", szTag.Substring(0, szTag.IndexOf("|"))); 
oUPDATE.AppendFormat("UPDATE {0} SET ", szTag.Substring(0, szTag.IndexOf("|"))); 
GetSQL(panel1.Controls, oUPDATE, oINSERTColumns, oINSERTValues);

//Remove the trailing comma
oUPDATE.Remove(oUPDATE.Length - 2, 2);
oUPDATE.AppendFormat(" WHERE {0} = {1}",
    szTag.Substring(szTag.IndexOf("|") + 1),
    iPrimaryKeyID.ToString());

//Remove the trailing comma
oINSERTColumns.Remove(oINSERTColumns.Length - 2, 2);
oINSERTValues.Remove(oINSERTValues.Length - 2, 2);
oINSERT.AppendFormat("{0} ) VALUES ( {1} )",
    oINSERTColumns.ToString(),
    oINSERTValues.ToString());

MessageBox.Show(oUPDATE.ToString());
MessageBox.Show(oINSERT.ToString());
```

此代码为所属`Form`对象绑定的表生成`INSERT`和`UPDATE`语句。`Form`对象的`Tag`属性保存一个管道分隔的字符串，指示数据表的表名和主键列。或者，您可以将`Form`对象子类化为自己的`Form`类，并自行添加`TableName`和`PrimaryKeyColumnName`属性。其余代码使用`StringBuilder`类创建 SQL。为了将列名和控件值关联起来，`GetSQL()`方法递归地遍历控件集合。该方法如清单 8-5 所示。

**清单 8-5. 遍历控件集合以获取列名和关联值**

```csharp
private void GetSQL(System.Windows.Forms.Control.ControlCollection oControls,
    StringBuilder oUPDATE,
    StringBuilder oINSERTColumns,
    StringBuilder oINSERTValues)
{
    string szControlType;
    string szColumnName;

    //iterate through every control in the control
    //collection of the owner object
    foreach (Control oSubControl in oControls)
    {
        //Get the name of the control type - ListBox, CheckBox, etc.
        szControlType = oSubControl.GetType().Name;

        //Find the control's saved data in the XML
        if (oSubControl.Tag != null)
        {
            szColumnName = oSubControl.Tag.ToString();
            oUPDATE.Append(szColumnName);
            oUPDATE.Append(" = ");
            oINSERTColumns.Append(szColumnName);

            switch (szControlType)
            {
                case "TextBox":
                    oUPDATE.Append("'");
                    oUPDATE.Append((SubControl).Text);
                    oUPDATE.Append("'");
                    oINSERTValues.Append("'");
                    oINSERTValues.Append((oSubControl).Text);
                    oINSERTValues.Append("'");
                    break;

                case "CheckBox":
                    oUPDATE.Append(((CheckBox)oSubControl).Checked ? "1" : "0"); 
                    oINSERTValues.Append(((CheckBox)oSubControl).Checked ? "1" : "0");
                    break;
            }

            oUPDATE.Append(", ");
            oINSERTValues.Append(", ");
            oINSERTColumns.Append(", ");
        }

        //Perform recursion to handle child controls
        if (oSubControl.HasChildren)
            GetSQL(oSubControl.Controls, oUPDATE, oINSERTColumns, oINSERTValues);
    }
}
```

任何`Tag`属性不为`null`的控件都被视为参与其中。当您单击图 8-2 所示屏幕中的“获取 SQL”按钮时，您将看到清单 8-6 中所示的 SQL 语句。

**图 8-2. SQL 生成**

**清单 8-6. 生成的 SQL 语句**

```sql
UPDATE Employees
SET FullTime = 0,
    FirstName = 'Carl',
    LastName = 'Smith'
```



