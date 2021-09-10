The `SetCollectionView` is used to remove duplicate entries in a collection source.

Example :
```csharp
public static ObservableCollection<string> People { get; } = new()
{
    "John",
    "Arthur",
    "Michel",
    "John",

};

public static void Test()
{
    MessageBox.Show(string.Join('\n', People), "people");
    MessageBox.Show(string.Join('\n', new SetCollectionView(People)), "set collection over people");
}
```

Result :

![image](https://user-images.githubusercontent.com/30344403/132868286-e404b61d-d9f6-4fcd-953b-6d73af478cdc.png)
![image](https://user-images.githubusercontent.com/30344403/132868339-1e40db32-1390-4b13-9340-e97bd892fb20.png)