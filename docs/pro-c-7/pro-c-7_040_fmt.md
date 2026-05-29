# 添加 `IRepo` 接口

我的模式版本从一个接口开始，该接口公开了你在数据访问库中将要使用的大部分标准方法。首先在 `AutoLotDAL` 项目中添加一个名为 `Repos` 的新文件夹。在 `Repos` 文件夹中添加一个名为 `IRepo` 的新接口。将 `using` 语句更新为以下内容：

```
using System.Collections.Generic;
```

完整的接口如下所示：

```
public interface IRepo<T> where T : EntityBase, new()
{
    int Add(T entity);
    int AddRange(IList<T> entities);
    int Save(T entity);
    int Delete(int id, byte[] timeStamp);
    int Delete(T entity);
    T GetOne(int? id);
    List<T> GetAll();
    List<T> ExecuteQuery(string sql);
    List<T> ExecuteQuery(string sql, object[] sqlParametersObjects);
}
```