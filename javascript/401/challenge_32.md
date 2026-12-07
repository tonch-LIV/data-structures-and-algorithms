# ***treeIntersection***

Find the values shared by two binary trees using a hashmap.  
The`treeIntersection()` function returns a JavaScript `Set`, so each shared value appears only once.  
Empty trees or trees without shared values produce an empty set.

## Whiteboard Process

![Whiteboard Process ](img/401_challenge32.png)  

### [figma](https://www.figma.com/board/ymw4lGKr5C8MkJUgRbnpes/challenge32_2binaryTrees?node-id=0-1&t=QjWGqTRD5CELSTLY-1)

## Approach & Efficiency

### **Approach Explanation**

The `traverseValues()` generator uses an explicit stack to visit each node in root-left-right order and supplies one value at a time.
The `treeIntersection()` function stores the first tree's values as keys in a hashmap, implemented with JavaScript's `Map`.  
It then traverses the second tree and adds any matching values to a `Set`.
This avoids repeatedly searching the first tree and prevents duplicate values in the result. Neither input tree is modified.

The implementation assumes numeric node values. Trees have a `root` property, and nodes have `value`, `left`, and `right` properties. Missing children may be null or omitted.

### **The Big-O**

**Time Complexity: O(n + m) on average**  
Here, `n` and `m` are the numbers of nodes in the two trees.  
Each node must be visited once.

**Space Complexity: O(n + m)**  
This worst case includes the hashmap, traversal stacks, and
returned set.

## Solution

```js
function traverseValues(tree) {
  if (!tree || !tree.root) {
    return;
  }

  const stack = [tree.root];

  while (stack.length > 0) {
    const node = stack.pop();

    yield node.value;

    // Push right first so the left child is visited first.
    if (node.right) {
      stack.push(node.right);
    }

    if (node.left) {
      stack.push(node.left);
    }
  }
}

function treeIntersection(firstTree, secondTree) {
  const shared = new Set();

  if (!firstTree?.root || !secondTree?.root) {
    return shared;
  }

  const firstValues = new Map();

  for (const value of traverseValues(firstTree)) {
    firstValues.set(value, true);
  }

  for (const value of traverseValues(secondTree)) {
    if (firstValues.has(value)) {
      shared.add(value);
    }
  }

  return shared;
}
```
<!-- CHECKLIST: Whiteboard Process -->

- [ ] Top-level README “Table of Contents” is updated
- [ ] README for this challenge is complete
  - [ ] Summary, Description, Approach & Efficiency, Solution
  - [ ] Picture of whiteboard
  - [ ] [Link to code](#solution)
- [ ] Feature tasks for this challenge are completed
- [ ] Unit tests written and passing
  - [ ] “Happy Path” - Expected outcome
  - [ ] Expected failure
  - [ ] Edge Case (if applicable/obvious)

<!----------------------------------------------------------------------------->
