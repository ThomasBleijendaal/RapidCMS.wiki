# RapidCMS Configuration API

When using RapidCMS, you will start out by adding `services.AddRapidCMS(config => {})` to the `ConfigureServices` 
of your ASP.NET Core application. This page shows what options you have. (This is a work in progresss)

## `ICmsConfig`

```csharp
public interface RapidCMS.Common.Models.Config.ICmsConfig
    : ICollectionConfig

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICmsConfig` | AddDashboardSection(`String` collectionAlias, `Boolean` edit = False) |  | 
| `ICmsConfig` | AddDashboardSection(`Type` customDashboardSectionType) |  | 
| `ICmsConfig` | AllowAnonymousUser() |  | 
| `ICmsConfig` | DangerouslyFiddleWithSemaphoreSettings(`Int32` maxCount) |  | 
| `ICmsConfig` | SetCustomLogin(`Type` loginType) |  | 
| `ICmsConfig` | SetSiteName(`String` siteName) |  | 


## `ICollectionConfig`

```csharp
public interface RapidCMS.Common.Models.Config.ICollectionConfig

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Alias |  | 
| `List<ICollectionConfig>` | Collections |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsUnique(`String` alias) |  | 
## `ICollectionConfigExtensions`

```csharp
public static class RapidCMS.Common.Extensions.ICollectionConfigExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollectionConfig` | AddCollection(this `ICollectionConfig` root, `String` alias, `String` name, `Action<ICollectionConfig<TEntity>>` configure) |  | 
| `ICollectionConfig<TEntity>` | AddSelfAsRecursiveCollection(this `ICollectionConfig<TEntity>` root) |  | 
| `List<Collection>` | ProcessCollections(this `ICollectionConfig` root) |  | 


## `ICollectionConfig<TEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.ICollectionConfig<TEntity>
    : ICollectionConfig

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollectionConfig<TEntity>` | AddDataView(`String` label, `Expression<Func<TEntity, Boolean>>` queryExpression) |  | 
| `ICollectionConfig<TEntity>` | AddEntityVariant(`String` name, `String` icon) |  | 
| `ICollectionConfig<TEntity>` | SetDataViewBuilder() |  | 
| `ICollectionConfig<TEntity>` | SetListEditor(`Action<IListEditorConfig<TEntity>>` configure) |  | 
| `ICollectionConfig<TEntity>` | SetListEditor(`ListType` listEditorType, `Action<IListEditorConfig<TEntity>>` configure) |  | 
| `ICollectionConfig<TEntity>` | SetListEditor(`ListType` listEditorType, `EmptyVariantColumnVisibility` emptyVariantColumnVisibility, `Action<IListEditorConfig<TEntity>>` configure) |  | 
| `ICollectionConfig<TEntity>` | SetListView(`Action<IListViewConfig<TEntity>>` configure) |  | 
| `ICollectionConfig<TEntity>` | SetNodeEditor(`Action<INodeEditorConfig<TEntity>>` configure) |  | 
| `ICollectionConfig<TEntity>` | SetNodeView(`Action<INodeViewConfig<TEntity>>` configure) |  | 
| `ICollectionConfig<TEntity>` | SetRepository() |  | 
| `ICollectionConfig<TEntity>` | SetTreeView(`EntityVisibilty` entityVisibility, `Expression<Func<TEntity, String>>` entityNameExpression = null) |  | 
| `ICollectionConfig<TEntity>` | SetTreeView(`EntityVisibilty` entityVisibility, `CollectionRootVisibility` rootVisibility, `Expression<Func<TEntity, String>>` entityNameExpression) |  | 
| `ICollectionConfig<TEntity>` | SetTreeView(`Expression<Func<TEntity, String>>` entityNameExpression) |  | 


## `ICollectionRelationConfig<TEntity, TRelatedEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.ICollectionRelationConfig<TEntity, TRelatedEntity>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ICollectionRelationConfig<TEntity, TRelatedEntity>` | SetElementDisplayProperties(`Expression`1[]` propertyExpressions) |  | 
| `ICollectionRelationConfig<TEntity, TRelatedEntity>` | SetElementIdProperty(`Expression<Func<TRelatedEntity, TValue>>` propertyExpression) |  | 
| `ICollectionRelationConfig<TEntity, TRelatedEntity>` | SetRepositoryParentIdProperty(`Expression<Func<TEntity, String>>` propertyExpression) |  | 


## `IDisplayFieldConfig<TEntity, TValue>`

```csharp
public interface RapidCMS.Common.Models.Config.IDisplayFieldConfig<TEntity, TValue>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisplayFieldConfig<TEntity, TValue>` | SetDescription(`String` description) |  | 
| `IDisplayFieldConfig<TEntity, TValue>` | SetName(`String` name) |  | 
| `IDisplayFieldConfig<TEntity, TValue>` | VisibleWhen(`Func<TEntity, Boolean>` predicate) |  | 


## `IDisplayPaneConfig<TEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.IDisplayPaneConfig<TEntity>
    : IHasButtons<IDisplayPaneConfig<TEntity>>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IDisplayFieldConfig<TEntity, String>` | AddField(`Expression<Func<TEntity, String>>` displayExpression, `Action<IDisplayFieldConfig<TEntity, String>>` configure = null) |  | 
| `IDisplayPaneConfig<TEntity>` | AddRelatedCollectionList(`String` collectionAlias, `Action<IRelatedCollectionListConfig<TEntity, TRelatedEntity>>` configure = null) |  | 
| `IDisplayPaneConfig<TEntity>` | AddSubCollectionList(`String` collectionAlias, `Action<ISubCollectionListConfig<TSubEntity>>` configure = null) |  | 
| `IDisplayPaneConfig<TEntity>` | SetLabel(`String` label) |  | 
| `IDisplayPaneConfig<TEntity>` | VisibleWhen(`Func<TEntity, Boolean>` predicate) |  | 


## `IEditorFieldConfig<TEntity, TValue>`

```csharp
public interface RapidCMS.Common.Models.Config.IEditorFieldConfig<TEntity, TValue>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEditorFieldConfig<TEntity, TValue>` | SetCollectionRelation(`String` collectionAlias, `Action<ICollectionRelationConfig<TEntity, TRelatedEntity>>` configure) |  | 
| `IEditorFieldConfig<TEntity, TValue>` | SetCollectionRelation(`Expression<Func<TValue, IEnumerable<TKey>>>` relatedElements, `String` collectionAlias, `Action<ICollectionRelationConfig<TEntity, TRelatedEntity>>` configure) |  | 
| `IEditorFieldConfig<TEntity, TValue>` | SetDataCollection() |  | 
| `IEditorFieldConfig<TEntity, TValue>` | SetDescription(`String` description) |  | 
| `IEditorFieldConfig<TEntity, TValue>` | SetName(`String` name) |  | 
| `IEditorFieldConfig<TEntity, TValue>` | SetReadonly(`Boolean` readonly = True) |  | 
| `IEditorFieldConfig<TEntity, TValue>` | SetType(`EditorType` type) |  | 
| `IEditorFieldConfig<TEntity, TValue>` | SetType(`Type` type) |  | 
| `IEditorFieldConfig<TEntity, TValue>` | VisibleWhen(`Func<TEntity, Boolean>` predicate) |  | 


## `IEditorPaneConfig<TEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.IEditorPaneConfig<TEntity>
    : IHasButtons<IEditorPaneConfig<TEntity>>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEditorFieldConfig<TEntity, TValue>` | AddField(`Expression<Func<TEntity, TValue>>` propertyExpression, `Action<IEditorFieldConfig<TEntity, TValue>>` configure = null) |  | 
| `IEditorPaneConfig<TEntity>` | AddRelatedCollectionList(`String` collectionAlias, `Action<IRelatedCollectionListConfig<TEntity, TRelatedEntity>>` configure = null) |  | 
| `IEditorPaneConfig<TEntity>` | AddSubCollectionList(`String` collectionAlias, `Action<ISubCollectionListConfig<TSubEntity>>` configure = null) |  | 
| `IEditorPaneConfig<TEntity>` | SetLabel(`String` label) |  | 
| `IEditorPaneConfig<TEntity>` | VisibleWhen(`Func<TEntity, Boolean>` predicate) |  | 


## `IHasButtons<TReturn>`

```csharp
public interface RapidCMS.Common.Models.Config.IHasButtons<TReturn>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TReturn` | AddCustomButton(`Type` buttonType, `String` label = null, `String` icon = null) |  | 
| `TReturn` | AddDefaultButton(`DefaultButtonType` type, `String` label = null, `String` icon = null, `Boolean` isPrimary = False) |  | 
| `TReturn` | AddPaneButton(`Type` paneType, `String` label = null, `String` icon = null, `Nullable<CrudType>` defaultCrudType = null) |  | 


## `IHasDisplayPanes<TEntity, TReturn>`

```csharp
public interface RapidCMS.Common.Models.Config.IHasDisplayPanes<TEntity, TReturn>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TReturn` | AddSection(`Action<IDisplayPaneConfig<TEntity>>` configure) |  | 
| `TReturn` | AddSection(`Type` customSectionType, `Action<IDisplayPaneConfig<TEntity>>` configure = null) |  | 
| `TReturn` | AddSection(`Action<IDisplayPaneConfig<TDerivedEntity>>` configure) |  | 
| `TReturn` | AddSection(`Type` customSectionType, `Action<IDisplayPaneConfig<TDerivedEntity>>` configure) |  | 


## `IHasDisplayTable<TEntity, TReturn>`

```csharp
public interface RapidCMS.Common.Models.Config.IHasDisplayTable<TEntity, TReturn>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TReturn` | AddRow(`Action<IDisplayPaneConfig<TEntity>>` configure) |  | 
| `TReturn` | AddRow(`Type` customSectionType, `Action<IDisplayPaneConfig<TEntity>>` configure) |  | 
| `TReturn` | AddRow(`Action<IDisplayPaneConfig<TDerivedEntity>>` configure) |  | 
| `TReturn` | AddRow(`Type` customSectionType, `Action<IDisplayPaneConfig<TDerivedEntity>>` configure) |  | 


## `IHasEditorPanes<TEntity, TReturn>`

```csharp
public interface RapidCMS.Common.Models.Config.IHasEditorPanes<TEntity, TReturn>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TReturn` | AddSection(`Action<IEditorPaneConfig<TEntity>>` configure) |  | 
| `TReturn` | AddSection(`Type` customSectionType, `Action<IEditorPaneConfig<TEntity>>` configure = null) |  | 
| `TReturn` | AddSection(`Action<IEditorPaneConfig<TDerivedEntity>>` configure) |  | 
| `TReturn` | AddSection(`Type` customSectionType, `Action<IEditorPaneConfig<TDerivedEntity>>` configure) |  | 


## `IHasPageSize<TReturn>`

```csharp
public interface RapidCMS.Common.Models.Config.IHasPageSize<TReturn>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TReturn` | SetPageSize(`Int32` pageSize) |  | 


## `IHasSearchBar<TReturn>`

```csharp
public interface RapidCMS.Common.Models.Config.IHasSearchBar<TReturn>

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TReturn` | SetSearchBarVisibility(`Boolean` visible) |  | 


## `IListEditorConfig<TEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.IListEditorConfig<TEntity>
    : IHasButtons<IListEditorConfig<TEntity>>, IHasPageSize<IListEditorConfig<TEntity>>, IHasSearchBar<IListEditorConfig<TEntity>>, IHasEditorPanes<TEntity, IListEditorConfig<TEntity>>

```

## `IListViewConfig<TEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.IListViewConfig<TEntity>
    : IHasButtons<IListViewConfig<TEntity>>, IHasPageSize<IListViewConfig<TEntity>>, IHasSearchBar<IListViewConfig<TEntity>>, IHasDisplayTable<TEntity, IListViewConfig<TEntity>>

```

## `INodeEditorConfig<TEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.INodeEditorConfig<TEntity>
    : IHasButtons<INodeEditorConfig<TEntity>>, IHasEditorPanes<TEntity, INodeEditorConfig<TEntity>>

```

## `INodeViewConfig<TEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.INodeViewConfig<TEntity>
    : IHasButtons<INodeViewConfig<TEntity>>, IHasDisplayPanes<TEntity, INodeViewConfig<TEntity>>

```

## `IRelatedCollectionListConfig<TEntity, TRelatedEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.IRelatedCollectionListConfig<TEntity, TRelatedEntity>

```

## `ISubCollectionListConfig<TSubEntity>`

```csharp
public interface RapidCMS.Common.Models.Config.ISubCollectionListConfig<TSubEntity>

```