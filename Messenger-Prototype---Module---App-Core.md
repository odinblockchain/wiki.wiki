# [MessengerPrototype](/odinblockchain/wiki/wiki/Messenger-Prototype-Webapp) :: [Module](/odinblockchain/wiki/wiki/Messenger-Prototype-Webapp#prototype-modules) :: AppCore

## AppCore.Overview
The **AppCore** module serves as a primary container of core functionality for this application. This includes the ability to alter the Application Header, show a Modal/Popup window, and a simple Identity service. Services that can affect or control the Application as a whole should be within AppCore.

## AppCore.Services

### AppHeaderService
#### Methods
```
AppHeaderService.setAppHeader(options: HeaderOptions)
// The Application Header options are reset to default values upon navigation to a new view.
```

#### Models
```
HeaderOptions = {
  (String) title: '', // Application Title
  (Boolean) showBackAction: false, // Show/hide the "Go Back" icon
  (Boolean) showMenuAction: false, // Show/hide "Dotted Menu" icon
  (MenuAction[]) actions: [] // Collection of MenuAction objects
}

MenuAction = {
  (String) label: '', // Label for action
  (String) link: '' // Changes view to this link when clicked
}
```

### AppModalService
#### Methods
```
AppModalService.showConfirmModal(options: ModalOptions{}) : Observable
// Display a confirmation modal window which will require the user to 
// choose an option of either "Yes" or "No".
// The selection can be observed and acted on by the caller.

AppModalServiceshowNoticeModal(options: ModalOptions{}) : Observable
// Display a notice modal window which will require the user to click
// "Ok" to continue.
// The selection can be observed and acted on by the caller.
```

#### Models
```
modalOpts = {
  (String) title: '', // Modal window title
  (String) body: '' // Modal window body content
}
```

### AppNotificationService
#### Methods
```
AppNotificationService.displayNotification(options: NotificationOptions{})
// Display a notification on the bottom of the Application which will disappear automatically after 5 seconds.
```

#### Models
```
NotificationOptions = {
  (String) body: '' // Notification body content
}
```

### IdentityService
#### Properties
```
IdentityService.personalKey
// A static key associated to the user of the Application.

IdentityService.personalName
// A static name associated to the user of the Application.
```