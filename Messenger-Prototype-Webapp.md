
# MessengerPrototype SPA
###### v0.1.0 (Prototype)
---
The MessengerPrototype Single Page Application ("**SPA**") serves as a baseline framework and interface design for the planned ODIN Messenger that will be developed natively on Android and iOS. While this web-based application may never be a fully running messenger / wallet, it will serve the community and internal developers allowing rapid design adjustments and push for open community feedback.

Alongside this SPA, there will be sufficient documentation demonstrating the commitment to transparency and developer information that the ODIN Messenger will adhere too. As such, you will find details about this how this SPA is setup, the various modules currently available, and how to even create your own module that will be able to communicate with other available SPA modules.

The idea here is to push for a collaborative community within ODIN where one solution could provide multiple uses for other problems. This will lead to our planned decentralised organisation where developers and third-parties can work collectively on building a robust platform utilising both on-chain and off-chain technology.

## SPA Framework
### Overview
This MessengerPrototype SPA has been developed on [Angular2](https://angular.io/). Angular is a JavaScript framework for dynamic web applications. Angular allows for the dissemination of code by forming it into a pattern known as Model-View-Controller ("**MVC**"). The MVC pattern pushes for better code reusability, code maintenance, and data abstraction.

Each Module within the MessengerPrototype 

### Development
The MessengerPrototype SPA is available publically on our Github Repository. **LINK HERE**. Feel free to fork and/or star our project to see how you can contribute your ideas! Issues and Pull-Requests can be opened and will be reviewed internally.

For information on how to setup the MessengerPrototype SPA locally on your computer, please view the **README** file on the Github Repository. **LINK HERE**.

### Feedback
Your comments and questions are welcomed! Feel free to bring up a discussion about this project or documentation within the Github Repo **LINK HERE** or on our **#Development** channel in our Discord Server.

## Prototype Modules
The modules that have currently been developed within this MessengerPrototype are independently scoped but allow for inter-module communication. When developing a module for this project, think about one task or solution that module can offer and focus on that one objective.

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

### :// AppHelpers

#### AppHelpers.Overview
The **AppHelpers** module is aimed to be used for reusable components and utility functions.

#### AppHelpers.Components
<details>
  <summary>LoadingComponent</summary>
  
  ##### `<app-loading></app-loading>`
  This is a simple component that displays "Loading" text and is used in numerous views to let the user know visually that their action is loading. Keeping a reusable component allows future design enhancements to only need to occur in one place.
</details>

### :// Feedback

#### Feedback.Overview
The **Feedback** module serves as the gateway for accepting user input. As an open-source, user-centric Messenger Prototype, this module allows direct engagement from the end user allowing them to provide ideas, questions, or constructive critisism.

#### Feedback.Services
<details>
  <summary>FeedbackService</summary>
  
  ##### `(Observable) fetchFeedbackTypes$()`
  Fetches available feedback types/categories that an end user can submit feedback to. Returns an array of FeedbackType objects. This can be observed by the caller to act upon the result.

  ##### `(Observable) postFeedback$(feedback Feedback{})`
  Submits a Feedback object to be saved externally.

  ```
  Feedback = {
    (String) type: '', // The unique key for a Feedback Type
    (String) subject: '', // Optional. The subject of their feedback
    (String) body: '', // The feedback body
  }
  
  FeedbackType = {
    (String) name: '', // Name of the feedback type / category
    (String) id: '' // Unique identifier of the feedback type / category
  }
  ```

</details>

### :// Messenger

#### Messenger.Overview
The **Messenger** module is a core module within this MessengerPrototype application. Currently, all messages and contacts are mocked. Automated mocked responses are sent back to the user after a successful message has been sent.

#### Messenger.Services
<details>
  <summary>MessengerService</summary>
  
  ##### `(Observable) sendMessage$(contactId: String, message: String, ?attachment: Mixed)`
  Observable and will return the generated `Message` object upon a successful message delivery.
  
  ##### `(Observable) createContact$(contact: Contact)`
  Observable and will return the newly created contact information if the contact was saved successfully.

  ##### `(Observable) fetchContacts$()`
  Observable and will return a collection of Contacts.
  
  ##### `(Observable) fetchContact$(contactId: String)`
  Observable and will return a specific contact based on a passed `contactId`. Will return `false` if no contact matches.
  
  ##### `(Observable) fetchContactMessages$(contactId: String)`
  Observable and will return messages for a specific contact based on a passed `contactId`. Will return `false` if no contact matches.
  
  ##### `(Observable) saveContact$(contact: Contact)`
  Observable and will return the updated contact information if the passed `Contact` exists and was updated successfully. Will return `false` if no contact matches.
  
  ##### `(Observable) deleteContact$(contact: Contact)`
  Observable and will return `true` if the passed `Contact` exists and was successfully deleted. Will return `false` if no contact matches.

  ```
  Contact = {
    (String) name: '', // The name for a contact
  }
  
  Message = {
    (String) contactId: '', // The unique ID of a contact the message was sent to
    (String) senderId: '', // The unique ID of the sender the message was sent from
    (String) body: '', // The body of the message
    (Object) attachment: {} // Optional. An attachment to append to the message
  }
  ```

</details>

### :// Wallet

#### Wallet.Overview
The **Wallet** module is a core module within this MessengerPrototype application. This prototype wallet initialises with two Addresses and one sample Transaction. All payment requests are routed to the Wallet Service where authorisation must granted by the user to confirm the transaction.

#### Wallet.Services
<details>
  <summary>WalletService</summary>
  
  ##### `(Observable) fetchWallet$()`
  Observable and will return the active wallet used within the MessengerPrototype application.
  
  ##### `(Observable) sendTransaction$(sendTo: String, amount: Number)`
  Observable and will return `true` if the transaction is valid, and is confirmed by the user via the [Confirmation Modal](/panoetic/wiki/wiki/Messenger-Prototype-Webapp/#displaynotificationoptions-). Returns `false` if the transaction is rejected.

  ```
  Wallet = {
    (Address[]) addresses: [], // A collection of Addresses
    (Transaction[]) transactions: [] // A collection of Transactions
  }
  
  Address = {
    (String) label: '', // A custom label for this address
    (Number) balance: 0, // The balance for this address
  }
  
  Transaction = {
    (String) fromPublicKey: '', // The public key of the sender
    (String) toPublicKey: '', // The public key of the recipient
    (Number) amount: 0, // The amount sent in the transaction
  }
  ```

</details>