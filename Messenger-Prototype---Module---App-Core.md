### :// AppCore

#### AppCore.Overview
The **AppCore** module serves as a primary container of core functionality for this application. This includes the ability to alter the Application Header, show a Modal/Popup window, and a simple Identity service. Services that can affect or control the Application as a whole should be within AppCore.

#### AppCore.Services
<details>
  <summary>AppHeaderService</summary>
  
  ##### `setAppHeader(headerOpts {})`
  The Application Header options are reset to default values upon navigation to a new view.

  ##### `(Observable) showNoticeModal(modalOpts {})`
  Display a notice modal window which will require the user to click "Ok" to continue. The selection can be observed and acted on by the caller.

  ```
  headerOpts = {
    (String) title: '', // Application Title
    (Boolean) showBackAction: false, //Show/hide the "Go Back" icon
    (Boolean) showMenuAction: false, // Show/hide "Dotted Menu" icon
    (Object[]) actions: [] // Collection of action objects
  }
  
  action = {
    (String) label: '', // Label for action
    (String) link: '' // Changes view to this link when clicked
  }
  ```

</details>
<details>
  <summary>AppModalService</summary>
  
  ##### `(Observable) showConfirmModal(modalOpts {})`
  Display a confirmation modal window which will require the user to choose an option of either "Yes" or "No". The selection can be observed and acted on by the caller.

  ##### `(Observable) showNoticeModal(modalOpts {})`
  Display a notice modal window which will require the user to click "Ok" to continue. The selection can be observed and acted on by the caller.

  ```
  modalOpts = {
    (String) title: '', // Modal window title
    (String) body: '' // Modal window body content
  }
  ```

</details>
<details>
  <summary>AppNotificationService</summary>
  
  ##### `displayNotification(options {})`
  Display a notification on the bottom of the Application which will disappear automatically after 5 seconds.

  ```
  options = {
    (String) body: '' // Notification body content
  }
  ```

</details>
<details>
  <summary>IdentityService</summary>
  
  ##### `personalKey`
  A static key associated to the user of the Application.
  
  ##### `personalName`
  A static name associated to the user of the Application.
</details>