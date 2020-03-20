Following are the folders and its description:
* components: it contains all the styles and components required to render UI. but not the data.
  * atoms: contains custom stylings for HTML elements.
  * molecules: uses multiple atoms to build components complex than HTML elements. ex: modals, switch components.
  * organisms: contains feature specific components that use atoms, molecules, and other organisms.
  * templates: snapshot or presentation component for our pages. it maintains the internal folder structure the same as the pages folder.
* content-loaders: loading screens for components.
* custom-hooks: custom fetch hooks create for data fetch logic.
* pages: are the real pages which contain logic to render different components. each page is mapped to the real-UI route.
* reducers: all the callback or actions after a state change happens here.
* routes: defines our public routes and API endpoints.
* themes: styled-components default theme for styles across the application.
* utils: utility files required across the application
* custom-hooks handle custom state logic for another component.
* hocs: contains wrappers with implementations like error boundaries, suspense wrapper to show loading after a lazy loading a chunk.
* actions: maintains constants for a specific feature.
* contexts: helps in maintaining high-level context API and consume it down the component.
