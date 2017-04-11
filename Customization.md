## Dialog Interactive

For full customization data in ViewController you need implement `SPRequestPermissionDialogInteractiveDataSourceInterface`. If you want override only some data (ex. titles and background view) - should extend class `SPRequestPermissionDialogInteractiveDataSource`

Then you should init assistant with this DataSource class:

```swift
let assistant = SPRequestPermissionAssistant.modules.dialog.interactive.create(with: [.Camera], dataSourceForController: CustomDataSource())
```

