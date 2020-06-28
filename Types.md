This section will be dedicated to type description used in OrchardCoreModule.WebApi.

Type index:
* [ContentItemIndex](https://github.com/Ujinjinjin/OrchardCoreModule.WebApi/wiki/Types#contentitemindex)
* [CallbackData](https://github.com/Ujinjinjin/OrchardCoreModule.WebApi/wiki/Types#callbackdata)

## ContentItemIndex

```csharp
/// <summary> Content index item </summary>
class ContentItemIndex<T>
{
    /// <summary> Content index ID </summary>
    public int Id { get; set; }

    /// <summary> Content item ID </summary>
    public string ContentItemId { get; set; }

    /// <summary> Linked document ID </summary>
    public int DocumentId { get; set; }

    /// <summary> Is it latest version of content item or not </summary>
    public bool Latest { get; set; }

    /// <summary> Is content item published or not </summary>
    public bool Published { get; set; }

    /// <summary> Technical name of an content type in CMS </summary>
    public string ContentType { get; set; }

    /// <summary> Content </summary>
    public T Content { get; set; }

    /// <summary> Is deleted </summary>
    public bool IsDeleted { get; set; }
}
```

## CallbackData

```csharp
class CallbackData
{
    /// <summary> Content Item Id </summary>
    public string ContentItemId { get; set; }

    /// <summary> Content Type </summary>
    public string ContentType { get; set; }

    /// <summary> Действие </summary>
    public CallbackAction Action { get; set; }
}
```
