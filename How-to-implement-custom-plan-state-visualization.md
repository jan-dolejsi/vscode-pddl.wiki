When debugging the JavaScript custom visualization logic, open _Help_ > _Toggle Developer Tools_ in your VS Code to see the output printed by `console.log` statements.

To see your code changes reflected in the view, re-open the view pane, or hide it (by switching to a different tab) and re-focus the view tab.

# Connecting visualization to PDDL domain file

The name of the JavaScript file must be configured in the `blocksworld.planviz.json` file next to the domain file. That is assuming the domain file is called `blocksworld.pddl`.

```json
{
    "customVisualization": "blocksWorldViz.js"
}
```

See [full example](https://github.com/jan-dolejsi/vscode-pddl-samples/blob/master/Blocksworld/blocksworld.planviz.json).

The JavaScript script should implement one of the 6 [visualization methods](https://github.com/jan-dolejsi/pddl-gantt/blob/master/src/CustomVisualization.ts). The visualization function shall be registered in the module export (matching the [naming](https://github.com/jan-dolejsi/pddl-gantt/blob/master/src/CustomVisualization.ts)):

```javascript
module.exports = {
   visualizePlanHtml: visualizePlanHtml, 
};
```

# Understanding the function arguments

There are 6 possible ways how to render plan or state. Let's take the following function that you can implement to inject your visualization to the `planVizDiv` HTML `div` Element:

```javascript
/**
 * Populates the `planVizDiv` element with the plan visualization of the `finalState`.
 * @param {HTMLDivElement} planVizDiv host element on the page
 * @param {Plan} plan plan to be visualized
 * @param {{variableValue: string, value: number | boolean}[]} finalState final state of the `plan`
 * @param {number} displayWidth desired width in pixels
 */
function visualizeStateInDiv(planVizDiv, plan, finalState, displayWidth) {
   for (const v of finalState) {
      console.log(`${v.variableName}: ${v.value}`);
   }

    //...
}
```

## Final state values

As the type hints in the JSDoc above indicate, the `finalState` is a list of name-value tuples, where the `value` may be a `number` or a `boolean`.

It may be simpler to work with it, if you summarize that vector to a map:

```javascript
   const valueMap = new Map(finalState.map(i => [i.variableName, i.value]));
```

Which may be easily read using `valueMap.get('predicate1 obj1 obj2');`.

## Accessing domain and problem info through the `plan`

To get the total list of PDDL constants and objects from the domain and problem file, you first need to merge the constants and the objects:

```javascript
   // get all domain constants plus problem objects
   const allObjects = plan.problem && plan.problem.getObjectsTypeMap()
      && plan.domain && plan.domain.getConstants()
      && plan.domain.getConstants().merge(plan.problem.getObjectsTypeMap());
```

Observe that the plan.problem and plan.domain may not be defined (in case the state/plan is being rendered without the association with the domain and problem. The statement above anticipates this and checks that they exist. If either of them was not set on the `plan` instance, this returns `undefined`.

If `allObjects` is populated, it provides access to the objects for each type. For example, you can request all `block` objects this way:

```javascript
allObjects.getTypeCaseInsensitive("block").getObjects()
``` 

The above returns array of strings.

However, since the `allObjects` may be undefined (i.e. the domain and problem were not available), the object names may be extracted from the plan

```javascript
   /** @type {string[]} block names */
   const blocks = allObjects ? 
      allObjects.getTypeCaseInsensitive("block").getObjects() :
      [...new Set(plan.steps.map(s => s.getObjects()).reduce((prev, cur) => prev.concat(cur)))]

   const sortedBlocks = blocks.sort();
````

# Fine-tuning the experience

The implementer is given the `displayWidth` (in pixels) and can decide on the _height_ of the content. For the visual stability of the display (expecially in the visual search debugger), it is recommended to set the height of the hosting element:

```javascript
   const height = displayWidth / 2;
   planVizDiv.style.height = `${height}px`;
```

It is also recommended to eliminate any randomness, so the same state always displays the same way. It is recommended to order all lists/sets lexicographically.

# Examples

- [Blocks world](https://github.com/jan-dolejsi/vscode-pddl-samples/blob/master/Blocksworld/blocksWorldViz.js)
- [Coffee machine](https://github.com/jan-dolejsi/vscode-pddl-samples/blob/master/CoffeeMachine/coffeeMachineView.js) gauges
- DriverLog ... work in progress