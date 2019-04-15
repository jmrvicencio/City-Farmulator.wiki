```C#
using SaveUtilsHelper;
```

|Methods|Return Type|
|-------------|-----------|
|**IncludeOnSave**(object **itemForsave**, string **databaseName**, string **databasePath**)|void|

# **IncludeOnSave** - Void
> (object **itemsForSave**, string **databaseName**, string **databasePath**)
<br>
A method to be called from the Start() method to include objects for the save queue.

**Parameters**
- **ItemForSave**: An Object Class to be passed to the method to queue for saving. Object data should not have a constructor for the mapper to work.
- **databaseName**: The name the database will be saved as
- **databasePath**: Folder path for where the file will be saved.



_Example usage:_

```C#
using SaveUtilsHelper;
using DBStrings;

public class ExampleClass: MonoBehaviour
{
    private void Start()
    {
        ExampleDataObject exampleData = new ExampleDataObject{exampleInt = 2};
        SaveHelper.IncludeOnSave(exampleData, DatabaseNames.testData);
    }
}

public class ExampleDataObject
{
    public int exampleInt{ get; set; }
}
```