## `ViewModelBase`

First of all, import the namespace, if desired :

```csharp
using Wildgoat.WPFUtility;
```

`ViewModelBase` is an abstract class that mimics `DependencyObject`, but while being an `INotifyPropertyChanged` mainly. Let's first create some view model class :

```csharp
public class PersonViewModel : ViewModelBase
{
    protected override Dictionary<string, PropertyDetails> SpecialProperties => null;
}
```

`SpecialProperties` is an abstract property of the `ViewModelBase` class, we will see that later.

Similar to `DependencyObject`, you will have `GetValue()` and `SetValue()`. To use them, you can do something like this :

```csharp
public class PersonViewModel : ViewModelBase
{
    public string Name
    {
        get
        {
            return (string)GetValue(nameof(Name));
        }
        set
        {
            SetValue(nameof(Name), value);
        }
    }

    protected override Dictionary<string, PropertyDetails> SpecialProperties => null;
}
```

Both methods takes a `string` as the identifier of the property (see `nameof(Name)`). By default, any property is set to `null`. The `SetValue()` method takes a second parameter, the value.

But be careful, as non-nullable values, like `struct` or native types will have an exception when trying to cast `null` to the desired type ! For example, we add this property :

```csharp
public int Age
{
    get
    {
        return (int)GetValue(nameof(Age));
    }
    set
    {
        SetValue(nameof(Age), value);
    }
}
```

As said, the default value is `null`. So to fix this, we have to look on `SpecialProperties`. This dictioànnary has a property identifier as the key, and a `PropertyDetails` object for special data attached to the property. Here is the constructor :

```csharp
public PropertyDetails(
    object? defaultValue = null,
    PropertyCallback? callback = null,
    PropertyValidation? validationRule = null,
    PropertyEdition? startEditing = null,
    PropertyEdition? revertEditing = null)
```

The first parameter is the default value of the property, exactly what we want. To implement this, our view model class now look like this :

```csharp
public class PersonViewModel : ViewModelBase
{
    public int Age
    {
        get
        {
            return (int)GetValue(nameof(Age));
        }
        set
        {
            SetValue(nameof(Age), value);
        }
    }

    public string Name
    {
        get
        {
            return (string)GetValue(nameof(Name));
        }
        set
        {
            SetValue(nameof(Name), value);
        }
    }

    protected override Dictionary<string, PropertyDetails> SpecialProperties { get; } = new Dictionary<string, PropertyDetails>
    {
        {
            // new entry for the Age property
            nameof(Age),
            new PropertyDetails(defaultValue:0) //the default Age is now 0
        }
    };
}
```

Let's have a look at the other parameters of `PropertyDetails` :

- `callback` : a simple callback method whenever the proprerty got changed :
```csharp
protected override Dictionary<string, PropertyDetails> SpecialProperties { get; } = new Dictionary<string, PropertyDetails>
{
    {
        nameof(Name),
        new PropertyDetails(
            callback: (sender, e) =>
            {
                Console.WriteLine($"{nameof(Name)} changed from {e.OldValue} to {e.NewValue}.");
            })
    }
};
```