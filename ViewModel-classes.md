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

As said, the default value is `null`. So to fix this, we have to look on `SpecialProperties`. This dictionnary has a property identifier as the key, and a `PropertyDetails` object for special data attached to the property. Here is the constructor :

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

 - `validationRule` : a method executed to returns a list of the different errors in the value :
```csharp
// The error type for an empty Name
private static readonly Error EmptyNameError = new Error(0, $"{nameof(Name)} can not be null or empty");

protected override Dictionary<string, PropertyDetails> SpecialProperties { get; } = new Dictionary<string, PropertyDetails>
{
    {
        nameof(Name),
        new PropertyDetails(
            validationRule: value =>
            {
                var str = (string)value;
                if (string.IsNullOrEmpty(str))
                    return new[] // we have to return a list since INotifyDataErrorInfo handle multiple errors
                    {
                        EmptyNameError
                    };
                else
                    return null; // no errors, we return either null, or an empty list
            })
    }
};
```

 - `startEditing` and `revertEditing` : these are only used by for the purpose of the `IEditableObject` interface. In some cases, an edition is not just changing the value of a property, but rather changing stuff inside the current value of the property. It may be the case for collections.

Take for example the following property :
```csharp
public ObservableCollection<PersonViewModel> Children { get; } = new ObservableCollection<PersonViewModel>();
```

It has no `set`, so the value can not be changed. So to handle a possible revert by calling `CancelEdit()`, you will have to provide a way to store the state of the property. To store this data, use the `startEditing` parameter :
```csharp
protected override Dictionary<string, PropertyDetails> SpecialProperties { get; } = new Dictionary<string, PropertyDetails>
{
    {
        nameof(Name),
        new PropertyDetails(
            startEditing:(object sender, object value, DataHolder holder) =>
            {
                var array = (ObservableCollection<PersonViewModel>)value;
                holder.Data = array.ToArray();
            })
    }
};
```

The `DataHolder` will keep stored the value given to him, that you will be able to use later. But we also have to provide a way to recover the stored data. We then use the `revertEditing` parameter :
```csharp
protected override Dictionary<string, PropertyDetails> SpecialProperties { get; } = new Dictionary<string, PropertyDetails>
{
    {
        nameof(Name),
        new PropertyDetails(
            startEditing:(object sender, object value, DataHolder holder) =>
            {
                var array = (ObservableCollection<PersonViewModel>)value;
                holder.Data = array.ToArray();
            },
            revertEditing:(object sender, object value, DataHolder holder) =>
            {
                var array = (ObservableCollection<PersonViewModel>)value;
                array.Clear(); // we remove the current values
                foreach (var item in (IEnumerable<PersonViewModel>)holder.Data)
                {
                    array.Add(item); // and we add the old values one by one
                }
            })
    }
};
```

Important note : For any `ICollection<T>`, there are build-in methods to handle the dataholder : `CollectionEditionDelegate.StartEditing` and `CollectionEditionDelegate.RevertEditing`. To use them, simply write this :
```csharp
protected override Dictionary<string, PropertyDetails> SpecialProperties { get; } = new Dictionary<string, PropertyDetails>
{
    {
        nameof(Name),
        new PropertyDetails(
            startEditing:CollectionEditionDelegate.StartEditing<PersonViewModel>,
            revertEditing:CollectionEditionDelegate.RevertEditing<PersonViewModel>)
    }
};
```

## `PropertyChangedPropagator`

Now this one is a more specific case, that even I don't know why I wrote this thing. Basically, Any property of a class that inherits this will be tracked if it has an `INotifyPropertyChanged` value. If it does, it just trigger the changes as himself.

Example :
```csharp
public class PersonViewModel : PropertyChangedPropagator
{
    private string name;
    private PersonViewModel? parent1;

    public string Name
    {
        get
        {
            return name;
        }
        set
        {
            name = value;
            OnPropertyChanged(nameof(Name));
        }
    }

    public PersonViewModel? Parent1
    {
        get
        {
            return parent1;
        }
        set
        {
            parent1 = value;
            OnPropertyChanged(nameof(Parent1));
        }
    }
}
```

Any change to the value of `Parent1` will be triggered by the main person, with the name "`Parent1.Name`" (if the name got changed). One issue someone can get into, is if there are two classes that has a property targeting each other, making an infinite amount of triggered events, probably crashing due to lack of memory to store the string at some point. To avoid this, mark the property with `PropagatorIgnoreAttribute` :
```csharp
[PropagatorIgnore]
public PersonViewModel? Parent1
{
    get
    {
        return parent1;
    }
    set
    {
        parent1 = value;
        OnPropertyChanged(nameof(Parent1));
    }
}
```

And that's it for this one, maybe someone will find a use for this one.