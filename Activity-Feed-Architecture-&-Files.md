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

- **[Activity Post Actions](https://github.com/involveMINT/iMPublic/blob/ac819468e84a2b233fd26b16dcb2bd4ef97bb2c2/libs/client/shared/data-access/src/lib/%2Bstate/activity-posts/activity-posts.actions.ts)** =>  An 'action' is a component of Angular state management that sends out a signal that something happened or needs to be done. They have similarities to functions in that releasing/invoking an action on the state management lifecycle will invoke some background action in the system. With actions you specify the name of the action (so others can listen for it) and the values that are passed along with that action. 
  - Examples:
    - `loadPosts` => signals that Activity Posts need to be loaded + presents params.
    - `loadPostsSuccess` => signals that Activity Posts have been fetched successfully + presents outputs.

- **[Activity Post Effects](https://github.com/involveMINT/iMPublic/blob/ac819468e84a2b233fd26b16dcb2bd4ef97bb2c2/libs/client/shared/data-access/src/lib/%2Bstate/activity-posts/activity-posts.effects.ts)** => An 'effect' is a component of Angular state management that listens for actions and perform corresponding effects on the system. It is where you define the *logic* for actions. For the most part, we use effects as a way to fetch data from the backend and then prepare it to be presented to the user interface. 
  - Ex:
    - `loadPosts$` => listens for `loadPosts` action via ofType(..) and then fetches the next page of Activity Posts and passes on a either a `loadPostsSuccess` or `loadPostsError` action with appropriate values into the state management lifecycle.

- **[Activity Post Reducer](https://github.com/involveMINT/iMPublic/blob/ac819468e84a2b233fd26b16dcb2bd4ef97bb2c2/libs/client/shared/data-access/src/lib/%2Bstate/activity-posts/activity-posts.reducer.ts)** => A 'reducer' is a component of Angular state management that listens for actions and performs state change to reduce the incoming data from the action into the existing state. There is a 'PostState' which defines the structure of the state for the reducer, and an 'initialState' which defines the initial values for the state (which is inputted to reduce new state when actions passed).
  - Ex:
    - `loadPostsSuccess` => listens for the `loadPostsSuccess` action (outputted by PostEffects) and creates a new PostState by taking the existing state and the values passed by the `loadPostsSuccess` (posts, page, limit) and merging them. This specific reducer does so by adding the new posts to the existing state posts, updating page to be the value of the action passed page, and checking the length of posts list returned.

- **[Activity Post Selector](https://github.com/involveMINT/iMPublic/blob/ac819468e84a2b233fd26b16dcb2bd4ef97bb2c2/libs/client/shared/data-access/src/lib/%2Bstate/activity-posts/activity-posts.selectors.ts)** =>  A 'selector' provides a memoized view of the Post State. It allows Angular components to pull from a memoized view of the state that can be updated as the data morphs.
  - Ex:
    - `getPosts` => provides a memoized view of the Post State by revealing all the current posts, pages loaded, limit, and if all pages are loaded.

- **[User Facade -- Activity Posts Additions](https://github.com/involveMINT/iMPublic/blob/feature/activity-feed/libs/client/shared/data-access/src/lib/+state/user.facade.ts#L655-L746)** => A 'facade' in the InvolveMINT repository is simply a wrapper around the NgRx components specified above ⬆️ that can be used in Angular components to make managing the state easier. Generally, there are dispatchers to dispatch 'actions' into the state lifecycle, selectors to allow components to easily access defined 'selectors', and action listeners that trigger when a specific action is observed. The highlighted code [here](https://github.com/involveMINT/iMPublic/blob/ac819468e84a2b233fd26b16dcb2bd4ef97bb2c2/libs/client/shell/src/lib/activityfeed/activityposts/activityposts.component.ts#L63-L79) shows how the `UserFacade` is utilized within a component to manage state.
  - Ex:
    - `posts.dispatchers.loadPosts` => selects from the state store the current posts, then dispatches a `loadPosts` actions to fetch the next page of posts (which will be picked up by 'effects' and passed along).
    - `posts.selectors.posts$` => selects from the state store the current posts using the `getPosts` selector and performs an initial load of Posts by dipsatching a `loadPosts` if nothing loaded yet; components can `pipe`/`subscribe` to this method to receive updates when the state changes.

### Client -> Server Orchestration 📞 ###
Client-Server orchestration is about getting the client and server to communicate (two separate projects that exist in different containers in production). The framework that is used is called [@orcha](https://github.com/jczacharia/orcha) and was built by a previous InvolveMINT developer. In essence, you create a generic orchestration (in domain) that is implemented in both the client and server and creates an RPC networking interface for you. An RPC allows you to call and fetch the data from the network (client -> server -> client) by simply doing a method call on the defined orchestration and passing the appropriate values.

### Server Application + Domain Services 🧮 ###
Server services are the heart of the server implementation. Domain services on the server side generally take the data definitions defined in the 'domain' and then implement them so that there is a table (or view) in the database that can store the information and provides ORM (Object Relational Mapping) features for easy/programmatic access to the values. Application services get forwarded RPC calls via orchestrations to the backend and are where developers need to put the logic that needs to be executed based on the orchestration call.