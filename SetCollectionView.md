The `SetCollectionView` is used to remove duplicate entries in a collection source.

Example :
```csharp
public static ObservableCollection<string> People { get; } = new()
{
    "John",
    "Arthur",
    "Michel",
    "John",
    "arthur"
};

public static void Test()
{
    MessageBox.Show(string.Join('\n', People), "people");
    MessageBox.Show(string.Join('\n', new SetCollectionView(People)), "set collection over people");
}

protected override void OnStartup(StartupEventArgs e)
{
    base.OnStartup(e);
    Test();
}
```

Result :

![image](https://user-images.githubusercontent.com/30344403/132868518-ade0b3cf-488f-4be7-8f4a-1aecebc2868f.png)
![image](https://user-images.githubusercontent.com/30344403/132868562-5fdb8caa-cf75-4bae-a3d2-210fde1f652d.png)

It is also possible to provide an `IEqualityComparer` :
```csharp
public class LoweredStringComparator : EqualityComparer<string>
{
    public override bool Equals(string x, string y)
    {
        return x?.ToLower() == y?.ToLower();
    }

    public override int GetHashCode(string obj)
    {
        return obj.ToLower().GetHashCode();
    }
}
```
```csharp
public static ObservableCollection<string> People { get; } = new()
{
    "John",
    "Arthur",
    "Michel",
    "John",
    "arthur"
};

public static void Test()
{
    MessageBox.Show(string.Join('\n', People), "people");
    MessageBox.Show(string.Join('\n', new SetCollectionView(People, new LoweredStringComparator())), "set collection over people");
}
```

Result :

![image](https://user-images.githubusercontent.com/30344403/132869407-2fc6b0ee-abd7-4f27-88fa-f3cedb80ad51.png)
![image](https://user-images.githubusercontent.com/30344403/132869450-1e375c8f-0aac-439e-af25-9ec82fa256c1.png)

Note : if the collection ever finds a duplicate, it keeps the first occurence and not the ones after.
