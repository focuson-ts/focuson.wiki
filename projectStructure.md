@focuson is using the capablity to 'focuson' a part of a complex immutable data structure and 'make changes' to that focused on part without changing the rest. By 'make changes' we mean 'copy and make a change to only the focused on section'

This capability allows us to compose state management in the same way that React allows composition of rendering logic. This state management can be in a gui (react or otherwise) or backend: it doesn't matter. 

# Low Level Code - Different types of utilities
* @focuson/utils
* @focuson/files

# Optics - Optics is a branch of functional programming that allows us to easily make change to immutable data structures
* @focuson/lens - ISO/Lens/Optionals .. These are tools that allow us to 'focuson' part of the data structure.
* @focuson/state - A state object consists of an optic (an optional) that is focused in on part of the main data, it also has the main data and a context that is needed for dependency injection. This state object can be passed around. It has methods that 'feel' like mutation methods but are in fact fully immutable and compliant with React's needs.

# For Gui Applications
* @focuson/pages - Handles displaying applications that have 'pages', including modal pages and modal popups.
* @focuson/fetcher - Retreives data from an api when it is needed, caching the results in the state
* @focuson/rest - RestCommands can be placed into the state that will be processed by this: this gives us the equivalent of Redux actions, but much more type safe and testable
* @focuson/focuson - bundles together the previous three projects

# For code generation of applications
* @focuson/forms - A code generator that makes a react application and a spring boot application from declarative statements of what is required

# testing
* lenstest - the tests of the other project are aggregated. The reasons for doing this are no longer valid so the tests will probably be moved back into their own projects



