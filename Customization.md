## Dialog Interactive

For full customization data in ViewController you need implement `SPRequestPermissionDialogInteractiveDataSourceInterface` and implement all functions. All comment you can find in class

```swift
class DataSource: SPRequestPermissionDialogInteractiveDataSourceInterface {
    
   //here implement protocol 
}
```

If you want override only some data (ex. titles and background view) - should extend class `SPRequestPermissionDialogInteractiveDataSource`:

```swift
class DataSource: SPRequestPermissionDialogInteractiveDataSource {
    
    //override title in dialog view
    override func headerTitle() -> String {
        return "New Title"
    }
}
```

Then you should init Assistant with this DataSource class:

```swift
let assistant = SPRequestPermissionAssistant.modules.dialog.interactive.create(with: [.Camera], dataSourceForController: DataSource())
```

## Native
Native module hasn't any data for customization