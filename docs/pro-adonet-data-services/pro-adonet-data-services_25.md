# 第 4 章：通过 ADO.NET 数据服务公开现有 WCF SOAP 服务和 .NET API

### 练习 4-4：为数据服务添加创建、更新和删除功能

在本练习中，你将在 LINQ to SQL `DataContext` 上实现 `IUpdatable` 接口，以便能够对服务执行写入操作。然后，你将在服务实现层编写一个更改拦截器，以重用服务现有业务逻辑层中的业务逻辑。本练习的完成代码可从 Apress 网站（`http://www.apress.com/book/source_code`）下载。

1. 使用练习 4-3 创建的解决方案，分别向 `Apress.Data.Services.CustomerService.Data` 和 `Apress.Data.Services.CustomerService.Data.Linq` 项目添加对 `Outage.Data.Services` 程序集的 .NET 组件引用。此引用是为了在数据上下文上实现 `IUpdatable` 接口所必需的。

2. 打开 `CustomerDataBaseDataContext.cs` 文件，该文件包含扩展 LINQ to SQL 设计器生成的类的 LINQ to SQL 分部类。在文件顶部，添加一个指向 `Outage.Data.Services` 的 `using` 声明。为此文件中的 `CustomerDataBaseDataContext` 类添加一个实现 `IUpdatable` 接口的分部类。此接口实现使用反射来引用传入的弱类型对象，并在 LINQ to SQL 数据上下文中执行方法，从而将接口与实现绑定。此代码如代码清单 4-4 所示。

**代码清单 4-4.** *为 LINQ to SQL 实现 IUpdatable 接口*

```
public partial class CustomerDataBaseDataContext : IUpdatable
{
    #region IUpdatable Members

    public void AddReferenceToCollection(object targetResource, string propertyName, object resourceToBeAdded)
    {
        Type type = targetResource.GetType();
        PropertyInfo collectionProperty = GetPropertyInfoForType(type, propertyName, false);
        object collection = collectionProperty.GetValue(targetResource, null);
        collection.GetType().InvokeMember("Add",
            BindingFlags.Public | BindingFlags.Instance |
            BindingFlags.InvokeMethod,
            null, collection, new object[] { resourceToBeAdded });
    }

    public void ClearChanges()
    {
        MethodInfo method = this.GetType().GetMethod("ClearCache",
            BindingFlags.Public | BindingFlags.NonPublic |
            BindingFlags.InvokeMethod);
        method.Invoke(this, null);
    }

    public object CreateResource(string containerName, string fullTypeName)
    {
        Type type = Type.GetType(fullTypeName);
        ITable table = GetTableForType(type);
        object value = Construct(type);
        table.InsertOnSubmit(value);
        return value;
    }

    public void DeleteResource(object targetResource)
    {
        ITable table = this.GetTable(targetResource.GetType());
        if (table != null)
        {
            throw new DataServiceException("Failed to locate table for resource");
        }
        table.DeleteOnSubmit(targetResource);
    }

    public object GetResource(IQueryable query, string fullTypeName)
    {
        object result = null;
        foreach (object item in query)
        {
            if (result != null)
            {
                throw new DataServiceException("Multiple resources found");
            }
            result = item;
        }
        if (result == null)
        {
            throw new DataServiceException("Resource not found");
        }
        if (fullTypeName != null)
        {
            if (result.GetType().FullName != fullTypeName)
            {
                throw new DataServiceException("Resource type mismatch");
            }
        }
        return result;
    }

    public object GetValue(object targetResource, string propertyName)
    {
        Type type = targetResource.GetType();
        PropertyInfo propertyInfo = GetPropertyInfoForType(type, propertyName, false);
        object value = null;
        try
        {
            value = pi.GetValue(targetResource, null);
        }
        catch (Exception ex)
        {
            throw new DataServiceException(string.Format(
                "Failed getting property {0} value", propertyName), ex);
        }
        return value;
    }

    public void RemoveReferenceFromCollection(object targetResource,
        string propertyName, object resourceToBeRemoved)
    {
        Type type = targetResource.GetType();
        PropertyInfo collectionProperty =
            GetPropertyInfoForType(type, propertyName, false);
        object collection = collectionProperty.GetValue(targetResource,
            null);
    }
}
```

**145**

```
        method.Invoke(this, null);
    }

    public object CreateResource(string containerName, string fullTypeName)
    {
        Type type = Type.GetType(fullTypeName);
        ITable table = GetTableForType(type);
        object value = Construct(type);
        table.InsertOnSubmit(value);
        return value;
    }

    public void DeleteResource(object targetResource)
    {
        ITable table = this.GetTable(targetResource.GetType());
        if (table != null)
        {
            throw new DataServiceException("Failed to locate table for resource");
        }
        table.DeleteOnSubmit(targetResource);
    }

    public object GetResource(IQueryable query, string fullTypeName)
    {
        object result = null;
        foreach (object item in query)
        {
            if (result != null)
            {
                throw new DataServiceException("Multiple resources found");
            }
            result = item;
        }
        if (result == null)
        {
            throw new DataServiceException("Resource not found");
        }
        if (fullTypeName != null)
        {
            if (result.GetType().FullName != fullTypeName)
            {
                throw new DataServiceException("Resource type mismatch");
            }
        }
        return result;
    }

    public object GetValue(object targetResource, string propertyName)
    {
        Type type = targetResource.GetType();
        PropertyInfo propertyInfo = GetPropertyInfoForType(type, propertyName, false);
        object value = null;
        try
        {
            value = pi.GetValue(targetResource, null);
        }
        catch (Exception ex)
        {
            throw new DataServiceException(string.Format(
                "Failed getting property {0} value", propertyName), ex);
        }
        return value;
    }

    public void RemoveReferenceFromCollection(object targetResource,
        string propertyName, object resourceToBeRemoved)
    {
        Type type = targetResource.GetType();
        PropertyInfo collectionProperty =
            GetPropertyInfoForType(type, propertyName, false);
        object collection = collectionProperty.GetValue(targetResource,
            null);
    }
}
```

**146**

```
        if (result == null)
        {
            throw new DataServiceException("Resource not found");
        }
        if (fullTypeName != null)
        {
            if (result.GetType().FullName != fullTypeName)
            {
                throw new DataServiceException("Resource type mismatch");
            }
        }
        return result;
    }

    public object GetValue(object targetResource, string propertyName)
    {
        Type type = targetResource.GetType();
        PropertyInfo propertyInfo = GetPropertyInfoForType(type, propertyName, false);
        object value = null;
        try
        {
            value = pi.GetValue(targetResource, null);
        }
        catch (Exception ex)
        {
            throw new DataServiceException(string.Format(
                "Failed getting property {0} value", propertyName), ex);
        }
        return value;
    }

    public void RemoveReferenceFromCollection(object targetResource,
        string propertyName, object resourceToBeRemoved)
    {
        Type type = targetResource.GetType();
        PropertyInfo collectionProperty =
            GetPropertyInfoForType(type, propertyName, false);
        object collection = collectionProperty.GetValue(targetResource,
            null);
    }
}
```



