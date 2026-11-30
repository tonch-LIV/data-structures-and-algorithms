# ***hashmapRepeat***

Find the first word that repeats when reading a string from left to right.  
The function ignores capitalization, treats punctuation and whitespace as separators, and counts numbers within the string as it would words.  
It returns the repeated word in lowercase, or an empty string if no repetition is found.

## Whiteboard Process

![Whiteboard Process ](img/401_challenge31.png)  

### [figma](https://www.figma.com/board/VzPZeUbM99KoZKxV7uKNae/challenge31_hashmapRepeat?node-id=0-1&t=g0PLyBNNLmn33M4V-1)

## Approach & Efficiency

### **Approach Explanation**

The text preparation was separated from repetition detection.  
The `prepareWords()` helper converts the input to lowercase and extracts sequences of English letters or digits.  
The `repeatedWord()` function then scans those words in order, using a hash map to remember each word encountered.  
Checking for an existing key before adding a word allows the function to return immediately when it finds the first repeat, without repeatedly searching previously visited words.

### **The Big-O**

**Time Complexity:O(n)**  
Let `n` be the number of characters for the input. Preparing the words processes the entire string.  
The search operation can return/stop once first repeated word has been found, rather than having to process the whole string.

**Space Complexity:O(1), O(n) as the worst case.**  
The output will always be the same regardless, a one word string of what is found as the repeat. However while processing, storage will increase dependent on the string being processed, so worst case is O(n).

## Solution

```js
function prepareWords(text) {
  return text.toLowerCase().match(/[a-z0-9]+/g) || [];
}

function repeatedWord(text) {
  const words = prepareWords(text);
  const seen = new Map();

  for (const word of words) {
    if (seen.has(word)) {
      return word;
    }

    seen.set(word, true);
  }

  return "";
}
```

### test / examples

```js
const assert = require("node:assert/strict");

// prepareWords: at least three assertions.
assert.deepEqual(
  prepareWords("Red, blue BLUE red"),
  ["red", "blue", "blue", "red"]
);

assert.deepEqual(
  prepareWords(""),
  []
);

assert.deepEqual(
  prepareWords("36...blue...36"),
  ["36", "blue", "36"]
);

// repeatedWord: happy path.
assert.equal(
  repeatedWord("Once upon a time, there was a brave princess who..."),
  "a"
);

// Empty input.
assert.equal(repeatedWord(""), "");

// No repeated words.
assert.equal(repeatedWord("an apple tree"), "");

// Numeric tokens count as words.
assert.equal(repeatedWord("36...blue...36"), "36");

// Capitalization does not affect comparison.
assert.equal(repeatedWord("It it"), "it");

// Surrounding punctuation does not affect comparison.
assert.equal(repeatedWord("summer, the summer"), "summer");

// Return the first word whose second occurrence is encountered.
assert.equal(repeatedWord("red blue blue red"), "blue");

// Different words remain distinct keys.
assert.equal(repeatedWord("cat act cat"), "cat");

// Whitespace-only input.
assert.equal(repeatedWord("   \t\n"), "");

console.log("All assertions passed.");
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
