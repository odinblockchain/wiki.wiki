
# MessengerPrototype SPA
###### v0.1.x (Prototype)
---
The MessengerPrototype Single Page Application ("**SPA**") serves as a baseline framework and interface design for the planned ODIN Messenger that will be developed natively on Android and iOS. While this web-based application may never be a fully running messenger / wallet, it will serve the community and internal developers allowing rapid design adjustments and push for open community feedback.

Alongside this SPA, there will be sufficient documentation demonstrating the commitment to transparency and developer information that the ODIN Messenger will adhere too. As such, you will find details about this how this SPA is setup, the various modules currently available, and how to even create your own module that will be able to communicate with other available SPA modules.

The idea here is to push for a collaborative community within ODIN where one solution could provide multiple uses for other problems. This will lead to our planned decentralised organisation where developers and third-parties can work collectively on building a robust platform utilising both on-chain and off-chain technology.

#### Notice --
This SPA is a working **Prototype**. As such, all messages, transactions, and activity are fake/mocked and stored locally on your browser. The available features and interface design may change with or without notice, but we appreciate and encourage any feedback you have!

## Prototype SPA Framework
### Overview
This Prototype SPA has been developed on [Angular2](https://angular.io/). Angular is a JavaScript framework for dynamic web applications. Angular allows for the dissemination of code by forming it into a pattern known as Model-View-Controller ("**MVC**"). The MVC pattern pushes for better code reusability, code maintenance, and data abstraction.

### Contributing
The MessengerPrototype SPA is available publically on our Github Repository. **LINK HERE**. Feel free to fork and/or star our project to see how you can contribute your ideas! Issues and Pull-Requests can be opened and will be reviewed internally.

For information on how to setup the MessengerPrototype SPA locally on your computer, please view the **README** file on the Github Repository.

When contributing, please follow the guidelines listed in the MessengerPrototype SPA README which can be found on its Github Repository. **LINK HERE**. These wiki pages should also reflect the most up to date information about new modules, or adjustments to the existing codebase.

### Feedback
Your comments and questions are welcomed! Feel free to bring up a discussion about this project or documentation within the Github Repo **LINK HERE** or on our **#Development** channel in our Discord Server.

## Prototype Modules
The modules that have currently been developed within this MessengerPrototype are independently scoped but allow for inter-module communication. When developing a module for this project, think about one task or solution that module can offer and focus on that one objective.

### [:// AppCore](/odinblockchain/wiki/wiki/Messenger-Prototype---Module---App-Core)
> The **AppCore** module serves as a primary container of core functionality for this application. This includes the ability to alter the Application Header, show a Modal/Popup window, and a simple Identity service. Services that can affect or control the Application as a whole should be within AppCore.

### [:// AppHelpers](/odinblockchain/wiki/wiki/Messenger-Prototype---Module---App-Helpers)
> The **AppHelpers** module is aimed to be used for reusable components and utility functions.

### [:// Feedback](/odinblockchain/wiki/wiki/Messenger-Prototype---Module---Feedback)
> The **Feedback** module serves as the gateway for accepting user input. As an open-source, user-centric Messenger Prototype, this module allows direct engagement from the end user allowing them to provide ideas, questions, or constructive critisism.

### [:// Messenger](/odinblockchain/wiki/wiki/Messenger-Prototype---Module---Messenger)
> The **Messenger** module is a core module within this MessengerPrototype application. Currently, all messages and contacts are mocked. Automated mocked responses are sent back to the user after a successful message has been sent.

### [:// Wallet](/odinblockchain/wiki/wiki/Messenger-Prototype---Module---Wallet)
> The **Wallet** module is a core module within this MessengerPrototype application. This prototype wallet initialises with two Addresses and one sample Transaction. All payment requests are routed to the Wallet Service where authorisation must granted by the user to confirm the transaction.

## Custom Modules
To demonstrate the collaborative development platform that is the MessengerPrototype, you can follow a straightforward guide that will discuss good development ethics and show how someone can create their own custom module and extend the ODIN Ecosystem.

**Coming Soon**