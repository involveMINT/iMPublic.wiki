The objective of this guide is to highlight the architecture for the newly added Activity Feed and walk through the files that were changed and how they interact. After reading this guide, you should be able to understand which files to edit to make changes and also how the InvolveMINT repository is built. Although the information here pertains to the Activity Feed, the files changed and the patterns are the general way to add features to the InvolveMINT repository and are helpful to any developer. 

*The code for the Activity Feed can be found on the [feature/activity-feed branch](https://github.com/involveMINT/iMPublic/tree/feature/activity-feed) although in the near future it may be merged into the [main](https://github.com/involveMINT/iMPublic)*

## Prerequisites ##

- Ensure that you are able to pull the codebase down and run it. Follow the instructions [here](https://github.com/involveMINT/iMPublic/blob/main/README.md).
- It *may* also be helpful to have completed the guide [here](https://github.com/involveMINT/iMPublic/wiki/Making-A-Full-Stack-Change-To-The-Project), so that you have a basic understanding of the InvolveMINT architecture, files, and system interactions.

## Activity Feed Architecture ##


## Activity Feed Files Explained ##

### Domain ℹ️ ###
As indicated by the library name, files within the *shared/domain* project define the *data domains* for each of the concepts within the InvolveMINT application. This is the location where developers need to make edits to define the general shape of a data object, the API/orchestration between the client-server and the inputs/outputs, queries for how data is fetched, generic logic, and more. Objects that have their domains defined here are able to be used in both the client & server projects via `import {...} from '@involvemint/shared/domain'`.

### Client Angular Components 💻 ###
These files are responsible for the *view* and are what most people would consider being the 'frontend' development. This is the location where developers need to make edits to define how users will see the InvolveMINT application, the data that will be used, and the logic that occurs. As indicated by the name, the InvolveMINT repository uses [Angular components](https://angular.io/guide/component-overview) to handle the rendering and business logic of front-end views.

### Client State Management 🌀 ###
These files are responsible for handling the management of state -- the data that the Angular components use to render a *view*. This is the location where developers need to make edits to define what happens based on state changes and how things get updated. To handle state management, the InvolveMINT repository uses [NgRx](https://ngrx.io/) to handle state management which requires knowledge of observables. 

### Client -> Server Orchestration 📞 ###
Client-Server orchestration is about getting the client and server to communicate (two separate projects that exist in different containers in production). The framework that is used is called [@orcha](https://github.com/jczacharia/orcha) and was built by a previous InvolveMINT developer. In essence, you create a generic orchestration (in domain) that is implemented in both the client and server and creates an RPC networking interface for you. An RPC allows you to call and fetch the data from the network (client -> server -> client) by simply doing a method call on the defined orchestration and passing the appropriate values.

### Server Application + Domain Services 🧮 ###
Server services are the heart of the server implementation. Domain services on the server side generally take the data definitions defined in the 'domain' and then implement them so that there is a table (or view) in the database that can store the information and provides ORM (Object Relational Mapping) features for easy/programmatic access to the values. Application services get forwarded RPC calls via orchestrations to the backend and are where developers need to put the logic that needs to be executed based on the orchestration call.