# Table of Contents
* [Project Structure](#project-structure)
* [Project Stack](#project-stack)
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

# Project Stack
Here is the list of technologies we're using for this project as well as a brief intro/description of each.
## NextJS
* A React framework that facilitates creating production-ready apps more effectively than just using CRA.
* **Key features**:
    * Page-based routing 
    * Static pre-rendering (i.e. we can pre-build our webpages with as much static HTML as possible, leaving dynamic JS like our React code to only be used at runtime. This improves SEO and performance.)
    * Automatic bundling based on pages (so we only load what is necessary for the current page. If we were to do this with CRA, we would need to manually do code-splitting with dynamic imports)
### Links
* [NextJS Homepage](https://nextjs.org)
* [NextJS Official Tutorial](https://nextjs.org/learn/basics/create-nextjs-app)
## D3.js
* A data visualization library that allows us to do standard DOM manipulation, but extended to be able to add and retrieve data to and from DOM elements, and generate layouts like trees that position nodes automatically for us.
### Links
* [D3.js Homepage](https://d3js.org)
* [D3 tutorial](https://d3indepth.com)
## TailwindCSS
* A CSS framework based on utility classes for quicker development. Every standard CSS property is mapped to a particular utility class. 
* TailwindCSS allows us to extend the utility classes easily to create our own specific design system.
* With Tailwind, it's a big mental shift from working in both HTML and CSS files, to just working in HTML entirely and updating/extending classes only when necessary (i.e. to extend Tailwind functionality). Instead of extracting elements into semantic classes, we instead extract based on components with utility classes applied to them.
### Links
* [Tailwind Homepage](https://tailwindcss.com/) (use this especially to look up the utility classes for the CSS property you're looking for)
* [Tailwind Playground (for testing)](https://play.tailwindcss.com/)

[Back to top](#table-of-contents)

# Contributing
## Adding new animations
### The animation feature explained
#### Elements & Steps
There are two important aspects of animation: the **animation elements** and the **animation steps**. 
##### Animation elements
The **elements** are any component on the screen that will change during the animation. In the case of tree traversal, it is the traversal element and all the text elements. The elements themselves are represented by objects in the form of:
```javascript
{
   id: <a unique identifier for the animation element>,
   component: <a React component representing the element itself>,
   componentProps: <any props necessary for the element (excluding the animation props, which are defined in the steps)>
}
```
##### Animation steps
The **steps** is an array with each element representing a snapshot of the animation at that particular step. It is in the form of:
```javascript
[{
   <elementID (i.e. 'id' of element object)>: {
       state: {
          <state-property>: <state-value for the current step>
       },
       config: {
          <config-property>: <config-value for the current step>
       },
    }, ...,
    log: <string representation of the current step to be added to the animation log>
}, ...]
```
The **state** object will directly correspond to props passed to the component when the animation is running. For example, with the traversal ring element for tree traversal, the state is in the form of:
```javascript
state: {
   'xy': [<x>, <y>]
}
```
Thus, during animation, the component, TraversalAnimationElement, will also take in a prop of 'xy' with the current animated value:
```javascript
<TraversalAnimationElement xy={xy} />
```
This mapping is automatically done for us. Just make sure your animation component can receive such a prop and render it appropriately.

The **config** object represents react-spring specific config for this particular animation element's step. In the case of the text elements for tree traversal, I needed to make sure that the change in appearance (i.e. black -> red) was instant rather than animated, so that specific config was
```javascript
config: {
   duration: 0
}
```
For more information on the types of configuration, refer to this [react-spring documentation page](https://www.react-spring.io/docs/hooks/api). However, most of the time, it will probably be used for duration: 0.

#### Data flow
*This section describes how animation data flows through the app.*
* Whenever isAnimatingMode is set to true (i.e. `setAnimatingMode(true)`), and there is a need to update steps, we generate the proper steps and elements based on their generator functions, initialized in AnimationContext as `animationStepGeneratorRef` and `animationElementGeneratorRef`, respectively.
   * We need to define these generator functions prior to toggling isAnimatingMode. Where they are defined depends on the scenario. 
      * In the case of tree traversal, we need to update such functions every time the user changes traversal such that, when animating mode is turned on, we have the most updated generator functions.
      * In the case of binary search tree, we need to update such functions whenever we click on any of the buttons (i.e. Insert Node, Delete Node, etc.) b/c each of these perform different tasks and thus require different steps and elements.
   * There's one other variable from the AnimationContext called `updateStepsRef`, and we also have to mutate this whenever we know we need to update steps, b/c AnimationManager will only run the generators if this is set to true.
### Concrete Steps for Animation
1. Attach `setAnimatingMode(true)` wherever we want to toggle animation from (in the case of binary search tree, it would probably be on every button click)
2. Update `stepGeneratorRef` / `algorithmStepsRef`, `animationStepGeneratorRef`, and `animationElementGeneratorRef` where necessary (i.e. in the case of binary search tree, it would probably be in every handle function in the Actions component, b/c every handle function results in different outcomes)
3. Toggle `updatedStepsRef` to true wherever you find you need to update steps (in the case of binary search tree, this will also probably be in every handle function. it's a bit redundant in this case b/c every button press we want to update steps, but for flexibility for future DSA we'll keep it like this)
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
 * Description ...
 * Responsibility: Render component and ...
 * @state state1 - Description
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

chore: Regular code maintenance

config: Everything related to project configuration/package management

[Back to top](#table-of-contents)