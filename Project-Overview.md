# Table of Contents
* [Project Structure](#project-structure)
* [Contributing](#contributing)
* [Git Commit Format](#git-commits)
# Project Structure
## /components
* Contains all components for every page, excluding the page components themselves.
* Everything not within the /pages subdirectory is more generalized components to be used throughout the app (e.g. /forms contains all universal form-related components)
* The **/pages subdirectory** contains the same structure as the **/pages root directory**. This is to make it more organized to develop custom components for every specific page.
    * Every page will have an /actions and /visualization folder, containing components for those specific sections of the page, as **every page has an action and visualization section**
## /pages
* Contains all the page components. 
* Every page represents a route, and every folder represents a new route segment (e.g. /pages/algorithm represents /algorithms)
* The index.jsx in every folder is the root route for its subroute (e.g. /pages/algorithms/index.jsx is equivalent to /algorithms url), while every other .jsx file represents the actual page name (e.g. /pages/algorithms/tree-traversal.jsx is equivalent to /algorithms/tree-traversal url) 
## /functions
* Contains all helper functions for the actual data structures and d3.
* Split into /algorithms and /data-structures to represent the two sections of our site (e.g. all algorithms like tree traversal and graph traversal should go here) This may change.
* /d3 subdirectories should contain d3-specific methods for a certain algorithm/data structure.
* /helper subdirectories should contain general methods for our data structure representations.
## /hooks
* Contains all custom React hooks.
* Custom hooks are used primarily to abstract functionality
* Examples:
    * **useForm**: Custom hook for all form functionality (i.e. handling form value state as well as validation methods)
    * **useAnimationControl**: Custom hook for all animation functionality (i.e. generating steps and animation methods)
## /contexts
* Contains all React contexts.
* Context is used to access values from anywhere in the component tree (within the Context provider) without having to prop drill.
* Examples:
    * **D3Context**: Context for d3 representation of our data structures. Now we can update and pull its value from anywhere.
    * **AnimationContext**: Context for animation information. Our main use case for this context is to be able to update animation state such as configuration or step generator functions more easily from anywhere in the component tree, and use such information mainly in the useAnimationControl hook.

[Back to top](#table-of-contents)
# Contributing
## Creating a new DSA page
1. Add the page component to /pages directory (look to [/pages](#pages) section above)
2. Within page component, render only the DSAPageLayout component, where you can pass in the Actions and Visualization sections. This will generate the appropriate UI for the page.
3. Create any custom state within the page component necessary to communicate between Actions and Visualization sections (use tree-traversal.jsx as reference)

Example:
```javascript
export default function PageName() {
   /* custom state */
   return (
      <DSAPageLayout actions={...} visualization={({ width, height}) => ...} />
}
```
## General Contributing Guidelines
**Work should be documented in a standardized way. Currently working on updating code to reflect this.**
### Helper functions
* All helper functions should have a signature explaining its purpose (in an active tone), params, and return. 

Example:
```javascript
/*
 * Does this specific action
 * @param {type} param1 Description
 * @param {type} param2 Description
 * @returns {type} Description
 *
 */
function helperFunction(param1, param2) {
    ...
    return null;
}
```
### React Components
* All React components should have its description and responsibility (if not just to render component) explained.
* All React state usage should be documented above the component as a comment. 
* All React useEffect usage should be documented to explain its effect(s) as well as reasoning for dependencies (if not obvious)
* All React props should have their propTypes defined above the component (it's currently all below but that will change. I think it makes more sense to define the types and descriptions of props before the component declaration, but lmk what u think if this should be changed)

Example:
```javascript
Component.propTypes = {
   prop1: PropTypes.any.isRequired
};

/**
 * Component that represents ...
 * Responsibility: Render component and ...
 * @state state1 Description
 */
function Component({ prop1 }) {
    const [state1, setState1] = useState(null);

    /**
     * Effect
     * ...
     *
     */
    useEffect(() => {
       ...
    }, []);

    return ...
}
```

[Back to top](#table-of-contents)
## Git Commits
### Commit Format

\<type\>: \<description of commit\>

\<extra description if necessary\>

### Commit Types

feat: The new feature you're adding to a particular application

fix: A bug fix

style: Feature and updates related to styling

refactor: Refactoring a specific section of the codebase (usually if it's not feature or fix but a change to the codebase, it'll be this type)

test: Everything related to testing

docs: Everything related to documentation

chore: Regular code maintenance (use this for merging with remote changes)

config: Everything related to project configuration/package management

[Back to top](#table-of-contents)