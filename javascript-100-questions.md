# 100 JavaScript Questions & Solutions (LeetCode Style)

> Each question includes 2 solutions: **Built-in Methods** and **Custom Approach**
> Total: 100 Questions | 200 Solutions

---

## **SECTION 1: STRING MANIPULATION (Questions 1-25)**

---

### **Q1: Reverse a String**

**Problem:** Write a function to reverse a given string.

**Solution 1 - Built-in Methods:**
```javascript
function reverseString(str) {
  return str.split('').reverse().join('');
}
console.log(reverseString("hello")); // "olleh"
```

**Solution 2 - Custom Approach:**
```javascript
function reverseString(str) {
  let reversed = '';
  for (let i = str.length - 1; i >= 0; i--) {
    reversed += str[i];
  }
  return reversed;
}
console.log(reverseString("hello")); // "olleh"
```

---

### **Q2: Check if String is Palindrome**

**Problem:** Check if a string reads the same forwards and backwards.

**Solution 1 - Built-in Methods:**
```javascript
function isPalindrome(str) {
  const reversed = str.split('').reverse().join('');
  return str === reversed;
}
console.log(isPalindrome("racecar")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isPalindrome(str) {
  let left = 0;
  let right = str.length - 1;
  while (left < right) {
    if (str[left] !== str[right]) return false;
    left++;
    right--;
  }
  return true;
}
console.log(isPalindrome("racecar")); // true
```

---

### **Q3: Count Vowels in a String**

**Problem:** Count the number of vowels in a given string.

**Solution 1 - Built-in Methods:**
```javascript
function countVowels(str) {
  const vowels = str.match(/[aeiou]/gi);
  return vowels ? vowels.length : 0;
}
console.log(countVowels("hello world")); // 3
```

**Solution 2 - Custom Approach:**
```javascript
function countVowels(str) {
  const vowelChars = 'aeiouAEIOU';
  let count = 0;
  for (let i = 0; i < str.length; i++) {
    for (let j = 0; j < vowelChars.length; j++) {
      if (str[i] === vowelChars[j]) {
        count++;
        break;
      }
    }
  }
  return count;
}
console.log(countVowels("hello world")); // 3
```

---

### **Q4: Check if Two Strings are Anagrams**

**Problem:** Check if two strings have the same characters in different order.

**Solution 1 - Built-in Methods:**
```javascript
function isAnagram(str1, str2) {
  return str1.split('').sort().join('') === str2.split('').sort().join('');
}
console.log(isAnagram("listen", "silent")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isAnagram(str1, str2) {
  if (str1.length !== str2.length) return false;
  const charCount = {};
  for (let i = 0; i < str1.length; i++) {
    charCount[str1[i]] = (charCount[str1[i]] || 0) + 1;
    charCount[str2[i]] = (charCount[str2[i]] || 0) - 1;
  }
  for (let key in charCount) {
    if (charCount[key] !== 0) return false;
  }
  return true;
}
console.log(isAnagram("listen", "silent")); // true
```

---

### **Q5: Find First Non-Repeating Character**

**Problem:** Find the first character that doesn't repeat.

**Solution 1 - Built-in Methods:**
```javascript
function firstNonRepeating(str) {
  for (let char of str) {
    if (str.indexOf(char) === str.lastIndexOf(char)) {
      return char;
    }
  }
  return null;
}
console.log(firstNonRepeating("aabbcdd")); // "c"
```

**Solution 2 - Custom Approach:**
```javascript
function firstNonRepeating(str) {
  const charCount = {};
  for (let i = 0; i < str.length; i++) {
    charCount[str[i]] = (charCount[str[i]] || 0) + 1;
  }
  for (let i = 0; i < str.length; i++) {
    if (charCount[str[i]] === 1) return str[i];
  }
  return null;
}
console.log(firstNonRepeating("aabbcdd")); // "c"
```

---

### **Q6: Reverse Words in a String**

**Problem:** Reverse the order of words in a sentence.

**Solution 1 - Built-in Methods:**
```javascript
function reverseWords(str) {
  return str.split(' ').reverse().join(' ');
}
console.log(reverseWords("hello world foo")); // "foo world hello"
```

**Solution 2 - Custom Approach:**
```javascript
function reverseWords(str) {
  let words = [];
  let word = '';
  for (let i = 0; i <= str.length; i++) {
    if (i === str.length || str[i] === ' ') {
      words.unshift(word);
      word = '';
    } else {
      word += str[i];
    }
  }
  return words.join(' ');
}
console.log(reverseWords("hello world foo")); // "foo world hello"
```

---

### **Q7: Check if String is Rotation of Another**

**Problem:** Check if one string is a rotation of another.

**Solution 1 - Built-in Methods:**
```javascript
function isRotation(str1, str2) {
  if (str1.length !== str2.length) return false;
  return (str1 + str1).includes(str2);
}
console.log(isRotation("abcde", "cdeab")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isRotation(str1, str2) {
  if (str1.length !== str2.length) return false;
  for (let i = 0; i < str1.length; i++) {
    let rotated = str1.slice(i) + str1.slice(0, i);
    if (rotated === str2) return true;
  }
  return false;
}
console.log(isRotation("abcde", "cdeab")); // true
```

---

### **Q8: Find All Substrings**

**Problem:** Find all substrings of a given string.

**Solution 1 - Built-in Methods:**
```javascript
function getSubstrings(str) {
  const substrings = [];
  for (let i = 0; i < str.length; i++) {
    for (let j = i + 1; j <= str.length; j++) {
      substrings.push(str.slice(i, j));
    }
  }
  return substrings;
}
console.log(getSubstrings("abc")); // ["a","ab","abc","b","bc","c"]
```

**Solution 2 - Custom Approach:**
```javascript
function getSubstrings(str) {
  const substrings = [];
  for (let i = 0; i < str.length; i++) {
    let substr = '';
    for (let j = i; j < str.length; j++) {
      substr += str[j];
      substrings.push(substr);
    }
  }
  return substrings;
}
console.log(getSubstrings("abc")); // ["a","ab","abc","b","bc","c"]
```

---

### **Q9: Longest Word in a String**

**Problem:** Find the longest word in a sentence.

**Solution 1 - Built-in Methods:**
```javascript
function longestWord(str) {
  return str.split(' ').reduce((longest, word) => 
    word.length > longest.length ? word : longest, '');
}
console.log(longestWord("The quick brown fox")); // "quick" or "brown"
```

**Solution 2 - Custom Approach:**
```javascript
function longestWord(str) {
  let longest = '';
  let current = '';
  for (let i = 0; i <= str.length; i++) {
    if (i === str.length || str[i] === ' ') {
      if (current.length > longest.length) {
        longest = current;
      }
      current = '';
    } else {
      current += str[i];
    }
  }
  return longest;
}
console.log(longestWord("The quick brown fox")); // "quick"
```

---

### **Q10: Capitalize First Letter of Each Word**

**Problem:** Capitalize the first letter of each word.

**Solution 1 - Built-in Methods:**
```javascript
function capitalizeWords(str) {
  return str.split(' ').map(word => 
    word.charAt(0).toUpperCase() + word.slice(1)).join(' ');
}
console.log(capitalizeWords("hello world")); // "Hello World"
```

**Solution 2 - Custom Approach:**
```javascript
function capitalizeWords(str) {
  let result = '';
  let capitalizeNext = true;
  for (let i = 0; i < str.length; i++) {
    if (str[i] === ' ') {
      result += ' ';
      capitalizeNext = true;
    } else if (capitalizeNext) {
      result += str[i].toUpperCase();
      capitalizeNext = false;
    } else {
      result += str[i];
    }
  }
  return result;
}
console.log(capitalizeWords("hello world")); // "Hello World"
```

---

### **Q11: Check if String Has All Unique Characters**

**Problem:** Check if all characters in string are unique.

**Solution 1 - Built-in Methods:**
```javascript
function hasUniqueChars(str) {
  return new Set(str).size === str.length;
}
console.log(hasUniqueChars("abcdef")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function hasUniqueChars(str) {
  const seen = {};
  for (let i = 0; i < str.length; i++) {
    if (seen[str[i]]) return false;
    seen[str[i]] = true;
  }
  return true;
}
console.log(hasUniqueChars("abcdef")); // true
```

---

### **Q12: Compress a String (Run-Length Encoding)**

**Problem:** Compress string like "aabbbcc" to "a2b3c2".

**Solution 1 - Built-in Methods:**
```javascript
function compress(str) {
  return str.replace(/(.)\1+/g, (match, char) => 
    char + match.length);
}
console.log(compress("aabbbcc")); // "a2b3c2"
```

**Solution 2 - Custom Approach:**
```javascript
function compress(str) {
  let compressed = '';
  let count = 1;
  for (let i = 1; i <= str.length; i++) {
    if (str[i] === str[i - 1]) {
      count++;
    } else {
      compressed += str[i - 1] + count;
      count = 1;
    }
  }
  return compressed;
}
console.log(compress("aabbbcc")); // "a2b3c2"
```

---

### **Q13: Find Longest Substring Without Repeating Characters**

**Problem:** Find length of longest substring without repeating chars.

**Solution 1 - Built-in Methods:**
```javascript
function longestUniqueSubstring(str) {
  let maxLength = 0;
  let start = 0;
  const seen = new Map();
  for (let i = 0; i < str.length; i++) {
    if (seen.has(str[i]) && seen.get(str[i]) >= start) {
      start = seen.get(str[i]) + 1;
    }
    seen.set(str[i], i);
    maxLength = Math.max(maxLength, i - start + 1);
  }
  return maxLength;
}
console.log(longestUniqueSubstring("abcabcbb")); // 3
```

**Solution 2 - Custom Approach:**
```javascript
function longestUniqueSubstring(str) {
  let maxLength = 0;
  for (let i = 0; i < str.length; i++) {
    const seen = {};
    let length = 0;
    for (let j = i; j < str.length; j++) {
      if (seen[str[j]]) break;
      seen[str[j]] = true;
      length++;
    }
    maxLength = Math.max(maxLength, length);
  }
  return maxLength;
}
console.log(longestUniqueSubstring("abcabcbb")); // 3
```

---

### **Q14: String to Camel Case**

**Problem:** Convert hyphenated string to camelCase.

**Solution 1 - Built-in Methods:**
```javascript
function toCamelCase(str) {
  return str.replace(/-([a-z])/g, (_, char) => char.toUpperCase());
}
console.log(toCamelCase("hello-world-foo")); // "helloWorldFoo"
```

**Solution 2 - Custom Approach:**
```javascript
function toCamelCase(str) {
  let result = '';
  let capitalizeNext = false;
  for (let i = 0; i < str.length; i++) {
    if (str[i] === '-') {
      capitalizeNext = true;
    } else if (capitalizeNext) {
      result += str[i].toUpperCase();
      capitalizeNext = false;
    } else {
      result += str[i];
    }
  }
  return result;
}
console.log(toCamelCase("hello-world-foo")); // "helloWorldFoo"
```

---

### **Q15: Find Duplicate Characters**

**Problem:** Find all duplicate characters in a string.

**Solution 1 - Built-in Methods:**
```javascript
function findDuplicates(str) {
  const duplicates = [];
  const charCount = str.split('').reduce((acc, char) => {
    acc[char] = (acc[char] || 0) + 1;
    return acc;
  }, {});
  for (let char in charCount) {
    if (charCount[char] > 1) duplicates.push(char);
  }
  return duplicates;
}
console.log(findDuplicates("programming")); // ["r", "g", "m"]
```

**Solution 2 - Custom Approach:**
```javascript
function findDuplicates(str) {
  const charCount = {};
  const duplicates = [];
  for (let i = 0; i < str.length; i++) {
    charCount[str[i]] = (charCount[str[i]] || 0) + 1;
  }
  for (let key in charCount) {
    if (charCount[key] > 1) duplicates.push(key);
  }
  return duplicates;
}
console.log(findDuplicates("programming")); // ["r", "g", "m"]
```

---

### **Q16: Check if String is Valid Shuffle**

**Problem:** Check if result is valid shuffle of two strings.

**Solution 1 - Built-in Methods:**
```javascript
function isValidShuffle(str1, str2, result) {
  if (str1.length + str2.length !== result.length) return false;
  let i = 0, j = 0, k = 0;
  while (k < result.length) {
    if (i < str1.length && result[k] === str1[i]) i++;
    else if (j < str2.length && result[k] === str2[j]) j++;
    else return false;
    k++;
  }
  return i === str1.length && j === str2.length;
}
console.log(isValidShuffle("abc", "def", "adbecf")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isValidShuffle(str1, str2, result) {
  if (str1.length + str2.length !== result.length) return false;
  const count = {};
  for (let i = 0; i < str1.length; i++) {
    count[str1[i]] = (count[str1[i]] || 0) + 1;
  }
  for (let i = 0; i < str2.length; i++) {
    count[str2[i]] = (count[str2[i]] || 0) + 1;
  }
  for (let i = 0; i < result.length; i++) {
    count[result[i]] = (count[result[i]] || 0) - 1;
    if (count[result[i]] < 0) return false;
  }
  return true;
}
console.log(isValidShuffle("abc", "def", "adbecf")); // true
```

---

### **Q17: Reverse Each Word in String**

**Problem:** Reverse each word while keeping order.

**Solution 1 - Built-in Methods:**
```javascript
function reverseEachWord(str) {
  return str.split(' ').map(word => 
    word.split('').reverse().join('')).join(' ');
}
console.log(reverseEachWord("hello world")); // "olleh dlrow"
```

**Solution 2 - Custom Approach:**
```javascript
function reverseEachWord(str) {
  let result = '';
  let wordStart = 0;
  for (let i = 0; i <= str.length; i++) {
    if (i === str.length || str[i] === ' ') {
      for (let j = i - 1; j >= wordStart; j--) {
        result += str[j];
      }
      if (i < str.length) result += ' ';
      wordStart = i + 1;
    }
  }
  return result;
}
console.log(reverseEachWord("hello world")); // "olleh dlrow"
```

---

### **Q18: Check if String Contains All Alphabets**

**Problem:** Check if string contains all 26 letters.

**Solution 1 - Built-in Methods:**
```javascript
function containsAllAlphabets(str) {
  const alphabet = 'abcdefghijklmnopqrstuvwxyz';
  return alphabet.split('').every(char => 
    str.toLowerCase().includes(char));
}
console.log(containsAllAlphabets("The quick brown fox jumps")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function containsAllAlphabets(str) {
  const found = {};
  for (let i = 0; i < str.length; i++) {
    const char = str[i].toLowerCase();
    if (char >= 'a' && char <= 'z') {
      found[char] = true;
    }
  }
  for (let i = 0; i < 26; i++) {
    if (!found[String.fromCharCode(97 + i)]) return false;
  }
  return true;
}
console.log(containsAllAlphabets("The quick brown fox jumps")); // true
```

---

### **Q19: Find All Permutations of a String**

**Problem:** Find all possible permutations.

**Solution 1 - Built-in Methods:**
```javascript
function getPermutations(str) {
  if (str.length <= 1) return [str];
  const permutations = [];
  for (let i = 0; i < str.length; i++) {
    const char = str[i];
    const remaining = str.slice(0, i) + str.slice(i + 1);
    const remainingPermutations = getPermutations(remaining);
    for (let perm of remainingPermutations) {
      permutations.push(char + perm);
    }
  }
  return permutations;
}
console.log(getPermutations("abc")); // ["abc","acb","bac","bca","cab","cba"]
```

**Solution 2 - Custom Approach:**
```javascript
function getPermutations(str) {
  if (str.length <= 1) return [str];
  const result = [];
  const chars = str.split('');
  function permute(start) {
    if (start === chars.length - 1) {
      result.push(chars.join(''));
      return;
    }
    for (let i = start; i < chars.length; i++) {
      [chars[start], chars[i]] = [chars[i], chars[start]];
      permute(start + 1);
      [chars[start], chars[i]] = [chars[i], chars[start]];
    }
  }
  permute(0);
  return result;
}
console.log(getPermutations("abc")); // ["abc","acb","bac","bca","cab","cba"]
```

---

### **Q20: Find Most Frequent Character**

**Problem:** Find the character that appears most often.

**Solution 1 - Built-in Methods:**
```javascript
function mostFrequentChar(str) {
  const charCount = [...str].reduce((acc, char) => {
    acc[char] = (acc[char] || 0) + 1;
    return acc;
  }, {});
  return Object.keys(charCount).reduce((a, b) => 
    charCount[a] > charCount[b] ? a : b);
}
console.log(mostFrequentChar("aabbbcc")); // "b"
```

**Solution 2 - Custom Approach:**
```javascript
function mostFrequentChar(str) {
  const charCount = {};
  let maxCount = 0;
  let maxChar = '';
  for (let i = 0; i < str.length; i++) {
    charCount[str[i]] = (charCount[str[i]] || 0) + 1;
    if (charCount[str[i]] > maxCount) {
      maxCount = charCount[str[i]];
      maxChar = str[i];
    }
  }
  return maxChar;
}
console.log(mostFrequentChar("aabbbcc")); // "b"
```

---

### **Q21: Remove Duplicates from String**

**Problem:** Remove duplicate characters from string.

**Solution 1 - Built-in Methods:**
```javascript
function removeDuplicates(str) {
  return [...new Set(str)].join('');
}
console.log(removeDuplicates("aabbbcc")); // "abc"
```

**Solution 2 - Custom Approach:**
```javascript
function removeDuplicates(str) {
  let result = '';
  const seen = {};
  for (let i = 0; i < str.length; i++) {
    if (!seen[str[i]]) {
      result += str[i];
      seen[str[i]] = true;
    }
  }
  return result;
}
console.log(removeDuplicates("aabbbcc")); // "abc"
```

---

### **Q22: Check if String is Isogram**

**Problem:** Check if no letter repeats (ignoring case).

**Solution 1 - Built-in Methods:**
```javascript
function isIsogram(str) {
  const lower = str.toLowerCase();
  return new Set(lower).size === lower.length;
}
console.log(isIsogram("Dermatoglyphics")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isIsogram(str) {
  const seen = {};
  for (let i = 0; i < str.length; i++) {
    const char = str[i].toLowerCase();
    if (seen[char]) return false;
    seen[char] = true;
  }
  return true;
}
console.log(isIsogram("Dermatoglyphics")); // true
```

---

### **Q23: Find Longest Common Prefix**

**Problem:** Find longest common prefix among array of strings.

**Solution 1 - Built-in Methods:**
```javascript
function longestCommonPrefix(strs) {
  if (!strs.length) return '';
  strs.sort();
  const first = strs[0];
  const last = strs[strs.length - 1];
  let prefix = '';
  for (let i = 0; i < first.length; i++) {
    if (first[i] === last[i]) prefix += first[i];
    else break;
  }
  return prefix;
}
console.log(longestCommonPrefix(["flower","flow","flight"])); // "fl"
```

**Solution 2 - Custom Approach:**
```javascript
function longestCommonPrefix(strs) {
  if (!strs.length) return '';
  let prefix = strs[0];
  for (let i = 1; i < strs.length; i++) {
    while (strs[i].indexOf(prefix) !== 0) {
      prefix = prefix.slice(0, -1);
      if (!prefix) return '';
    }
  }
  return prefix;
}
console.log(longestCommonPrefix(["flower","flow","flight"])); // "fl"
```

---

### **Q24: Check if String is Valid Parentheses**

**Problem:** Check if parentheses are balanced.

**Solution 1 - Built-in Methods:**
```javascript
function isValidParentheses(str) {
  let count = 0;
  for (let char of str) {
    if (char === '(') count++;
    if (char === ')') count--;
    if (count < 0) return false;
  }
  return count === 0;
}
console.log(isValidParentheses("(())")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isValidParentheses(str) {
  const stack = [];
  for (let i = 0; i < str.length; i++) {
    if (str[i] === '(') {
      stack.push(str[i]);
    } else if (str[i] === ')') {
      if (stack.length === 0) return false;
      stack.pop();
    }
  }
  return stack.length === 0;
}
console.log(isValidParentheses("(())")); // true
```

---

### **Q25: Find All Pairs with Given Sum in String Indices**

**Problem:** Find pairs of indices where characters sum to target.

**Solution 1 - Built-in Methods:**
```javascript
function findPairs(str, target) {
  const pairs = [];
  const charValues = {};
  for (let i = 0; i < str.length; i++) {
    const needed = target - str.charCodeAt(i);
    if (charValues[needed] !== undefined) {
      pairs.push([charValues[needed], i]);
    }
    charValues[str.charCodeAt(i)] = i;
  }
  return pairs;
}
console.log(findPairs("abcdef", 200)); // [[0, 4]] (a=97, e=101)
```

**Solution 2 - Custom Approach:**
```javascript
function findPairs(str, target) {
  const pairs = [];
  for (let i = 0; i < str.length; i++) {
    for (let j = i + 1; j < str.length; j++) {
      if (str.charCodeAt(i) + str.charCodeAt(j) === target) {
        pairs.push([i, j]);
      }
    }
  }
  return pairs;
}
console.log(findPairs("abcdef", 200)); // [[0, 4]]
```

---

## **SECTION 2: ARRAY OPERATIONS (Questions 26-50)**

---

### **Q26: Find Maximum Element in Array**

**Problem:** Find the largest element in an array.

**Solution 1 - Built-in Methods:**
```javascript
function findMax(arr) {
  return Math.max(...arr);
}
console.log(findMax([3, 7, 2, 9, 1])); // 9
```

**Solution 2 - Custom Approach:**
```javascript
function findMax(arr) {
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > max) max = arr[i];
  }
  return max;
}
console.log(findMax([3, 7, 2, 9, 1])); // 9
```

---

### **Q27: Find Second Largest Element**

**Problem:** Find the second largest element.

**Solution 1 - Built-in Methods:**
```javascript
function secondLargest(arr) {
  const unique = [...new Set(arr)].sort((a, b) => b - a);
  return unique[1];
}
console.log(secondLargest([3, 7, 2, 9, 9])); // 7
```

**Solution 2 - Custom Approach:**
```javascript
function secondLargest(arr) {
  let max = -Infinity, second = -Infinity;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] > max) {
      second = max;
      max = arr[i];
    } else if (arr[i] > second && arr[i] !== max) {
      second = arr[i];
    }
  }
  return second;
}
console.log(secondLargest([3, 7, 2, 9, 9])); // 7
```

---

### **Q28: Reverse an Array**

**Problem:** Reverse the elements of an array.

**Solution 1 - Built-in Methods:**
```javascript
function reverseArray(arr) {
  return arr.reverse();
}
console.log(reverseArray([1, 2, 3, 4, 5])); // [5, 4, 3, 2, 1]
```

**Solution 2 - Custom Approach:**
```javascript
function reverseArray(arr) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    [arr[left], arr[right]] = [arr[right], arr[left]];
    left++;
    right--;
  }
  return arr;
}
console.log(reverseArray([1, 2, 3, 4, 5])); // [5, 4, 3, 2, 1]
```

---

### **Q29: Flatten Nested Array**

**Problem:** Flatten a deeply nested array.

**Solution 1 - Built-in Methods:**
```javascript
function flattenArray(arr) {
  return arr.flat(Infinity);
}
console.log(flattenArray([1, [2, [3, [4]]]])); // [1, 2, 3, 4]
```

**Solution 2 - Custom Approach:**
```javascript
function flattenArray(arr) {
  const result = [];
  function flatten(current) {
    for (let i = 0; i < current.length; i++) {
      if (Array.isArray(current[i])) {
        flatten(current[i]);
      } else {
        result.push(current[i]);
      }
    }
  }
  flatten(arr);
  return result;
}
console.log(flattenArray([1, [2, [3, [4]]]])); // [1, 2, 3, 4]
```

---

### **Q30: Remove Duplicates from Array**

**Problem:** Remove all duplicate elements.

**Solution 1 - Built-in Methods:**
```javascript
function removeDuplicates(arr) {
  return [...new Set(arr)];
}
console.log(removeDuplicates([1, 2, 2, 3, 4, 4])); // [1, 2, 3, 4]
```

**Solution 2 - Custom Approach:**
```javascript
function removeDuplicates(arr) {
  const unique = [];
  for (let i = 0; i < arr.length; i++) {
    if (!unique.includes(arr[i])) {
      unique.push(arr[i]);
    }
  }
  return unique;
}
console.log(removeDuplicates([1, 2, 2, 3, 4, 4])); // [1, 2, 3, 4]
```

---

### **Q31: Find Intersection of Two Arrays**

**Problem:** Find common elements between two arrays.

**Solution 1 - Built-in Methods:**
```javascript
function intersection(arr1, arr2) {
  return arr1.filter(item => arr2.includes(item));
}
console.log(intersection([1, 2, 3], [2, 3, 4])); // [2, 3]
```

**Solution 2 - Custom Approach:**
```javascript
function intersection(arr1, arr2) {
  const result = [];
  for (let i = 0; i < arr1.length; i++) {
    for (let j = 0; j < arr2.length; j++) {
      if (arr1[i] === arr2[j] && !result.includes(arr1[i])) {
        result.push(arr1[i]);
      }
    }
  }
  return result;
}
console.log(intersection([1, 2, 3], [2, 3, 4])); // [2, 3]
```

---

### **Q32: Find Union of Two Arrays**

**Problem:** Find all unique elements from both arrays.

**Solution 1 - Built-in Methods:**
```javascript
function union(arr1, arr2) {
  return [...new Set([...arr1, ...arr2])];
}
console.log(union([1, 2, 3], [2, 3, 4])); // [1, 2, 3, 4]
```

**Solution 2 - Custom Approach:**
```javascript
function union(arr1, arr2) {
  const result = [...arr1];
  for (let i = 0; i < arr2.length; i++) {
    if (!result.includes(arr2[i])) {
      result.push(arr2[i]);
    }
  }
  return result;
}
console.log(union([1, 2, 3], [2, 3, 4])); // [1, 2, 3, 4]
```

---

### **Q33: Rotate Array by K Positions**

**Problem:** Rotate array right by k positions.

**Solution 1 - Built-in Methods:**
```javascript
function rotateArray(arr, k) {
  k = k % arr.length;
  return [...arr.slice(-k), ...arr.slice(0, -k)];
}
console.log(rotateArray([1, 2, 3, 4, 5], 2)); // [4, 5, 1, 2, 3]
```

**Solution 2 - Custom Approach:**
```javascript
function rotateArray(arr, k) {
  k = k % arr.length;
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    result.push(arr[(i + arr.length - k) % arr.length]);
  }
  return result;
}
console.log(rotateArray([1, 2, 3, 4, 5], 2)); // [4, 5, 1, 2, 3]
```

---

### **Q34: Find Pair with Given Sum**

**Problem:** Find two numbers that add up to target.

**Solution 1 - Built-in Methods:**
```javascript
function twoSum(arr, target) {
  const seen = new Map();
  for (let i = 0; i < arr.length; i++) {
    const needed = target - arr[i];
    if (seen.has(needed)) return [seen.get(needed), i];
    seen.set(arr[i], i);
  }
  return null;
}
console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

**Solution 2 - Custom Approach:**
```javascript
function twoSum(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = i + 1; j < arr.length; j++) {
      if (arr[i] + arr[j] === target) return [i, j];
    }
  }
  return null;
}
console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

---

### **Q35: Find Missing Number in Array**

**Problem:** Find missing number from 1 to n.

**Solution 1 - Built-in Methods:**
```javascript
function findMissing(arr) {
  const n = arr.length + 1;
  const expectedSum = (n * (n + 1)) / 2;
  return expectedSum - arr.reduce((a, b) => a + b, 0);
}
console.log(findMissing([1, 2, 4, 5, 6])); // 3
```

**Solution 2 - Custom Approach:**
```javascript
function findMissing(arr) {
  const n = arr.length + 1;
  const expectedSum = (n * (n + 1)) / 2;
  let actualSum = 0;
  for (let i = 0; i < arr.length; i++) {
    actualSum += arr[i];
  }
  return expectedSum - actualSum;
}
console.log(findMissing([1, 2, 4, 5, 6])); // 3
```

---

### **Q36: Merge Two Sorted Arrays**

**Problem:** Merge two sorted arrays into one sorted array.

**Solution 1 - Built-in Methods:**
```javascript
function mergeSorted(arr1, arr2) {
  return [...arr1, ...arr2].sort((a, b) => a - b);
}
console.log(mergeSorted([1, 3, 5], [2, 4, 6])); // [1, 2, 3, 4, 5, 6]
```

**Solution 2 - Custom Approach:**
```javascript
function mergeSorted(arr1, arr2) {
  const result = [];
  let i = 0, j = 0;
  while (i < arr1.length && j < arr2.length) {
    if (arr1[i] < arr2[j]) {
      result.push(arr1[i++]);
    } else {
      result.push(arr2[j++]);
    }
  }
  while (i < arr1.length) result.push(arr1[i++]);
  while (j < arr2.length) result.push(arr2[j++]);
  return result;
}
console.log(mergeSorted([1, 3, 5], [2, 4, 6])); // [1, 2, 3, 4, 5, 6]
```

---

### **Q37: Find Duplicate Elements**

**Problem:** Find all elements that appear more than once.

**Solution 1 - Built-in Methods:**
```javascript
function findDuplicates(arr) {
  return arr.filter((item, index) => 
    arr.indexOf(item) !== index)
    .filter((item, index, self) => self.indexOf(item) === index);
}
console.log(findDuplicates([1, 2, 3, 2, 4, 3])); // [2, 3]
```

**Solution 2 - Custom Approach:**
```javascript
function findDuplicates(arr) {
  const count = {};
  const duplicates = [];
  for (let i = 0; i < arr.length; i++) {
    count[arr[i]] = (count[arr[i]] || 0) + 1;
  }
  for (let key in count) {
    if (count[key] > 1) duplicates.push(Number(key));
  }
  return duplicates;
}
console.log(findDuplicates([1, 2, 3, 2, 4, 3])); // [2, 3]
```

---

### **Q38: Chunk Array**

**Problem:** Split array into chunks of given size.

**Solution 1 - Built-in Methods:**
```javascript
function chunkArray(arr, size) {
  const chunks = [];
  for (let i = 0; i < arr.length; i += size) {
    chunks.push(arr.slice(i, i + size));
  }
  return chunks;
}
console.log(chunkArray([1, 2, 3, 4, 5], 2)); // [[1, 2], [3, 4], [5]]
```

**Solution 2 - Custom Approach:**
```javascript
function chunkArray(arr, size) {
  const chunks = [];
  let chunk = [];
  for (let i = 0; i < arr.length; i++) {
    chunk.push(arr[i]);
    if (chunk.length === size || i === arr.length - 1) {
      chunks.push(chunk);
      chunk = [];
    }
  }
  return chunks;
}
console.log(chunkArray([1, 2, 3, 4, 5], 2)); // [[1, 2], [3, 4], [5]]
```

---

### **Q39: Find Peak Element**

**Problem:** Find element greater than its neighbors.

**Solution 1 - Built-in Methods:**
```javascript
function findPeak(arr) {
  for (let i = 1; i < arr.length - 1; i++) {
    if (arr[i] > arr[i - 1] && arr[i] > arr[i + 1]) {
      return i;
    }
  }
  return -1;
}
console.log(findPeak([1, 3, 2, 4, 1])); // 1 or 3
```

**Solution 2 - Custom Approach:**
```javascript
function findPeak(arr) {
  if (arr.length === 1) return 0;
  if (arr[0] > arr[1]) return 0;
  if (arr[arr.length - 1] > arr[arr.length - 2]) return arr.length - 1;
  for (let i = 1; i < arr.length - 1; i++) {
    if (arr[i] > arr[i - 1] && arr[i] > arr[i + 1]) return i;
  }
  return -1;
}
console.log(findPeak([1, 3, 2, 4, 1])); // 1 or 3
```

---

### **Q40: Sort Array Without sort()**

**Problem:** Sort array in ascending order without using sort().

**Solution 1 - Built-in Methods:**
```javascript
function sortArray(arr) {
  return arr.sort((a, b) => a - b);
}
console.log(sortArray([5, 2, 8, 1, 9])); // [1, 2, 5, 8, 9]
```

**Solution 2 - Custom Approach (Bubble Sort):**
```javascript
function sortArray(arr) {
  for (let i = 0; i < arr.length; i++) {
    for (let j = 0; j < arr.length - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}
console.log(sortArray([5, 2, 8, 1, 9])); // [1, 2, 5, 8, 9]
```

---

### **Q41: Find Subarray with Given Sum**

**Problem:** Find contiguous subarray that sums to target.

**Solution 1 - Built-in Methods:**
```javascript
function subarraySum(arr, target) {
  let sum = 0;
  const map = new Map();
  map.set(0, -1);
  for (let i = 0; i < arr.length; i++) {
    sum += arr[i];
    if (map.has(sum - target)) return [map.get(sum - target) + 1, i];
    map.set(sum, i);
  }
  return null;
}
console.log(subarraySum([1, 2, 3, 7, 5], 12)); // [1, 3]
```

**Solution 2 - Custom Approach:**
```javascript
function subarraySum(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    let sum = 0;
    for (let j = i; j < arr.length; j++) {
      sum += arr[j];
      if (sum === target) return [i, j];
    }
  }
  return null;
}
console.log(subarraySum([1, 2, 3, 7, 5], 12)); // [1, 3]
```

---

### **Q42: Product of Array Except Self**

**Problem:** Return product of all elements except self.

**Solution 1 - Built-in Methods:**
```javascript
function productExceptSelf(arr) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    let product = 1;
    for (let j = 0; j < arr.length; j++) {
      if (i !== j) product *= arr[j];
    }
    result.push(product);
  }
  return result;
}
console.log(productExceptSelf([1, 2, 3, 4])); // [24, 12, 8, 6]
```

**Solution 2 - Custom Approach:**
```javascript
function productExceptSelf(arr) {
  const left = new Array(arr.length).fill(1);
  const right = new Array(arr.length).fill(1);
  for (let i = 1; i < arr.length; i++) {
    left[i] = left[i - 1] * arr[i - 1];
  }
  for (let i = arr.length - 2; i >= 0; i--) {
    right[i] = right[i + 1] * arr[i + 1];
  }
  return arr.map((_, i) => left[i] * right[i]);
}
console.log(productExceptSelf([1, 2, 3, 4])); // [24, 12, 8, 6]
```

---

### **Q43: Find Maximum Subarray Sum (Kadane's Algorithm)**

**Problem:** Find contiguous subarray with largest sum.

**Solution 1 - Built-in Methods:**
```javascript
function maxSubarraySum(arr) {
  let maxSum = arr[0];
  let currentSum = arr[0];
  for (let i = 1; i < arr.length; i++) {
    currentSum = Math.max(arr[i], currentSum + arr[i]);
    maxSum = Math.max(maxSum, currentSum);
  }
  return maxSum;
}
console.log(maxSubarraySum([-2, 1, -3, 4, -1, 2, 1, -5, 4])); // 6
```

**Solution 2 - Custom Approach:**
```javascript
function maxSubarraySum(arr) {
  let maxSum = -Infinity;
  for (let i = 0; i < arr.length; i++) {
    let currentSum = 0;
    for (let j = i; j < arr.length; j++) {
      currentSum += arr[j];
      if (currentSum > maxSum) maxSum = currentSum;
    }
  }
  return maxSum;
}
console.log(maxSubarraySum([-2, 1, -3, 4, -1, 2, 1, -5, 4])); // 6
```

---

### **Q44: Find Majority Element**

**Problem:** Find element appearing more than n/2 times.

**Solution 1 - Built-in Methods:**
```javascript
function majorityElement(arr) {
  const count = {};
  for (let num of arr) {
    count[num] = (count[num] || 0) + 1;
    if (count[num] > arr.length / 2) return num;
  }
}
console.log(majorityElement([3, 3, 4, 2, 3, 3, 3])); // 3
```

**Solution 2 - Custom Approach:**
```javascript
function majorityElement(arr) {
  let candidate = arr[0];
  let count = 1;
  for (let i = 1; i < arr.length; i++) {
    if (count === 0) {
      candidate = arr[i];
      count = 1;
    } else if (arr[i] === candidate) {
      count++;
    } else {
      count--;
    }
  }
  return candidate;
}
console.log(majorityElement([3, 3, 4, 2, 3, 3, 3])); // 3
```

---

### **Q45: Trapping Rain Water**

**Problem:** Calculate water trapped between bars.

**Solution 1 - Built-in Methods:**
```javascript
function trapRainWater(height) {
  let left = 0, right = height.length - 1;
  let leftMax = 0, rightMax = 0;
  let water = 0;
  while (left < right) {
    if (height[left] < height[right]) {
      leftMax = Math.max(leftMax, height[left]);
      water += leftMax - height[left];
      left++;
    } else {
      rightMax = Math.max(rightMax, height[right]);
      water += rightMax - height[right];
      right--;
    }
  }
  return water;
}
console.log(trapRainWater([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1])); // 6
```

**Solution 2 - Custom Approach:**
```javascript
function trapRainWater(height) {
  let water = 0;
  for (let i = 0; i < height.length; i++) {
    let leftMax = height[i];
    for (let j = 0; j < i; j++) {
      leftMax = Math.max(leftMax, height[j]);
    }
    let rightMax = height[i];
    for (let j = i + 1; j < height.length; j++) {
      rightMax = Math.max(rightMax, height[j]);
    }
    water += Math.min(leftMax, rightMax) - height[i];
  }
  return water;
}
console.log(trapRainWater([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1])); // 6
```

---

### **Q46: Find Smallest Missing Positive**

**Problem:** Find smallest missing positive integer.

**Solution 1 - Built-in Methods:**
```javascript
function firstMissingPositive(arr) {
  const set = new Set(arr);
  let i = 1;
  while (set.has(i)) i++;
  return i;
}
console.log(firstMissingPositive([3, 4, -1, 1])); // 2
```

**Solution 2 - Custom Approach:**
```javascript
function firstMissingPositive(arr) {
  const contains = {};
  for (let num of arr) {
    if (num > 0) contains[num] = true;
  }
  for (let i = 1; i <= arr.length + 1; i++) {
    if (!contains[i]) return i;
  }
  return 1;
}
console.log(firstMissingPositive([3, 4, -1, 1])); // 2
```

---

### **Q47: Dutch National Flag (Sort 0s, 1s, 2s)**

**Problem:** Sort array of 0s, 1s, and 2s.

**Solution 1 - Built-in Methods:**
```javascript
function sortColors(arr) {
  return arr.sort((a, b) => a - b);
}
console.log(sortColors([2, 0, 2, 1, 1, 0])); // [0, 0, 1, 1, 2, 2]
```

**Solution 2 - Custom Approach (Three-way partition):**
```javascript
function sortColors(arr) {
  let low = 0, mid = 0, high = arr.length - 1;
  while (mid <= high) {
    if (arr[mid] === 0) {
      [arr[low], arr[mid]] = [arr[mid], arr[low]];
      low++;
      mid++;
    } else if (arr[mid] === 1) {
      mid++;
    } else {
      [arr[mid], arr[high]] = [arr[high], arr[mid]];
      high--;
    }
  }
  return arr;
}
console.log(sortColors([2, 0, 2, 1, 1, 0])); // [0, 0, 1, 1, 2, 2]
```

---

### **Q48: Find Longest Consecutive Sequence**

**Problem:** Find length of longest consecutive sequence.

**Solution 1 - Built-in Methods:**
```javascript
function longestConsecutive(arr) {
  const set = new Set(arr);
  let longest = 0;
  for (let num of set) {
    if (!set.has(num - 1)) {
      let current = num;
      let streak = 1;
      while (set.has(current + 1)) {
        current++;
        streak++;
      }
      longest = Math.max(longest, streak);
    }
  }
  return longest;
}
console.log(longestConsecutive([100, 4, 200, 1, 3, 2])); // 4
```

**Solution 2 - Custom Approach:**
```javascript
function longestConsecutive(arr) {
  arr.sort((a, b) => a - b);
  let longest = 1;
  let current = 1;
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] === arr[i - 1]) continue;
    if (arr[i] === arr[i - 1] + 1) {
      current++;
    } else {
      current = 1;
    }
    longest = Math.max(longest, current);
  }
  return longest;
}
console.log(longestConsecutive([100, 4, 200, 1, 3, 2])); // 4
```

---

### **Q49: Move All Zeros to End**

**Problem:** Move all zeros to end while maintaining order.

**Solution 1 - Built-in Methods:**
```javascript
function moveZeros(arr) {
  const zeros = arr.filter(x => x === 0);
  const nonZeros = arr.filter(x => x !== 0);
  return [...nonZeros, ...zeros];
}
console.log(moveZeros([0, 1, 0, 3, 12])); // [1, 3, 12, 0, 0]
```

**Solution 2 - Custom Approach:**
```javascript
function moveZeros(arr) {
  let pos = 0;
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] !== 0) {
      arr[pos++] = arr[i];
    }
  }
  while (pos < arr.length) {
    arr[pos++] = 0;
  }
  return arr;
}
console.log(moveZeros([0, 1, 0, 3, 12])); // [1, 3, 12, 0, 0]
```

---

### **Q50: Find Minimum in Rotated Sorted Array**

**Problem:** Find minimum element in rotated sorted array.

**Solution 1 - Built-in Methods:**
```javascript
function findMin(arr) {
  return Math.min(...arr);
}
console.log(findMin([4, 5, 6, 7, 0, 1, 2])); // 0
```

**Solution 2 - Custom Approach (Binary Search):**
```javascript
function findMin(arr) {
  let left = 0, right = arr.length - 1;
  while (left < right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] > arr[right]) {
      left = mid + 1;
    } else {
      right = mid;
    }
  }
  return arr[left];
}
console.log(findMin([4, 5, 6, 7, 0, 1, 2])); // 0
```

---

## **SECTION 3: MATH & NUMBERS (Questions 51-75)**

---

### **Q51: Fibonacci Sequence**

**Problem:** Return nth Fibonacci number.

**Solution 1 - Built-in Methods:**
```javascript
function fibonacci(n) {
  return n <= 1 ? n : fibonacci(n - 1) + fibonacci(n - 2);
}
console.log(fibonacci(10)); // 55
```

**Solution 2 - Custom Approach (Iterative):**
```javascript
function fibonacci(n) {
  if (n <= 1) return n;
  let prev = 0, curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}
console.log(fibonacci(10)); // 55
```

---

### **Q52: Check if Number is Prime**

**Problem:** Check if a number is prime.

**Solution 1 - Built-in Methods:**
```javascript
function isPrime(n) {
  if (n < 2) return false;
  return !Array.from({length: Math.floor(Math.sqrt(n)) - 1}, 
    (_, i) => i + 2).some(i => n % i === 0);
}
console.log(isPrime(17)); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isPrime(n) {
  if (n < 2) return false;
  if (n === 2) return true;
  if (n % 2 === 0) return false;
  for (let i = 3; i <= Math.sqrt(n); i += 2) {
    if (n % i === 0) return false;
  }
  return true;
}
console.log(isPrime(17)); // true
```

---

### **Q53: Find GCD of Two Numbers**

**Problem:** Find Greatest Common Divisor.

**Solution 1 - Built-in Methods:**
```javascript
function gcd(a, b) {
  return b === 0 ? a : gcd(b, a % b);
}
console.log(gcd(48, 18)); // 6
```

**Solution 2 - Custom Approach:**
```javascript
function gcd(a, b) {
  while (b !== 0) {
    const temp = b;
    b = a % b;
    a = temp;
  }
  return a;
}
console.log(gcd(48, 18)); // 6
```

---

### **Q54: Find LCM of Two Numbers**

**Problem:** Find Least Common Multiple.

**Solution 1 - Built-in Methods:**
```javascript
function lcm(a, b) {
  return (a * b) / gcd(a, b);
}
function gcd(a, b) {
  return b === 0 ? a : gcd(b, a % b);
}
console.log(lcm(12, 18)); // 36
```

**Solution 2 - Custom Approach:**
```javascript
function lcm(a, b) {
  let max = a > b ? a : b;
  while (true) {
    if (max % a === 0 && max % b === 0) return max;
    max++;
  }
}
console.log(lcm(12, 18)); // 36
```

---

### **Q55: Convert Decimal to Binary**

**Problem:** Convert decimal number to binary string.

**Solution 1 - Built-in Methods:**
```javascript
function toBinary(n) {
  return n.toString(2);
}
console.log(toBinary(10)); // "1010"
```

**Solution 2 - Custom Approach:**
```javascript
function toBinary(n) {
  if (n === 0) return "0";
  let binary = '';
  while (n > 0) {
    binary = (n % 2) + binary;
    n = Math.floor(n / 2);
  }
  return binary;
}
console.log(toBinary(10)); // "1010"
```

---

### **Q56: Check if Number is Power of Two**

**Problem:** Check if number is power of two.

**Solution 1 - Built-in Methods:**
```javascript
function isPowerOfTwo(n) {
  return n > 0 && (n & (n - 1)) === 0;
}
console.log(isPowerOfTwo(16)); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isPowerOfTwo(n) {
  if (n <= 0) return false;
  while (n > 1) {
    if (n % 2 !== 0) return false;
    n = n / 2;
  }
  return true;
}
console.log(isPowerOfTwo(16)); // true
```

---

### **Q57: Factorial of a Number**

**Problem:** Calculate factorial of n.

**Solution 1 - Built-in Methods:**
```javascript
function factorial(n) {
  return n <= 1 ? 1 : n * factorial(n - 1);
}
console.log(factorial(5)); // 120
```

**Solution 2 - Custom Approach (Iterative):**
```javascript
function factorial(n) {
  let result = 1;
  for (let i = 2; i <= n; i++) {
    result *= i;
  }
  return result;
}
console.log(factorial(5)); // 120
```

---

### **Q58: Sum of Digits**

**Problem:** Find sum of all digits of a number.

**Solution 1 - Built-in Methods:**
```javascript
function sumOfDigits(n) {
  return Math.abs(n).toString().split('').reduce((sum, d) => 
    sum + parseInt(d), 0);
}
console.log(sumOfDigits(12345)); // 15
```

**Solution 2 - Custom Approach:**
```javascript
function sumOfDigits(n) {
  n = Math.abs(n);
  let sum = 0;
  while (n > 0) {
    sum += n % 10;
    n = Math.floor(n / 10);
  }
  return sum;
}
console.log(sumOfDigits(12345)); // 15
```

---

### **Q59: Check Armstrong Number**

**Problem:** Check if number equals sum of its digits raised to power of digits count.

**Solution 1 - Built-in Methods:**
```javascript
function isArmstrong(n) {
  const digits = n.toString().split('');
  const sum = digits.reduce((acc, d) => 
    acc + Math.pow(parseInt(d), digits.length), 0);
  return sum === n;
}
console.log(isArmstrong(153)); // true (1³ + 5³ + 3³ = 153)
```

**Solution 2 - Custom Approach:**
```javascript
function isArmstrong(n) {
  const temp = n;
  let sum = 0;
  let digits = 0;
  let num = n;
  while (num > 0) {
    digits++;
    num = Math.floor(num / 10);
  }
  num = temp;
  while (num > 0) {
    let power = 1;
    const digit = num % 10;
    for (let i = 0; i < digits; i++) power *= digit;
    sum += power;
    num = Math.floor(num / 10);
  }
  return sum === temp;
}
console.log(isArmstrong(153)); // true
```

---

### **Q60: Find All Prime Factors**

**Problem:** Find all prime factors of a number.

**Solution 1 - Built-in Methods:**
```javascript
function primeFactors(n) {
  const factors = [];
  for (let i = 2; i <= n; i++) {
    while (n % i === 0) {
      factors.push(i);
      n /= i;
    }
  }
  return factors;
}
console.log(primeFactors(60)); // [2, 2, 3, 5]
```

**Solution 2 - Custom Approach:**
```javascript
function primeFactors(n) {
  const factors = [];
  let divisor = 2;
  while (n >= 2) {
    if (n % divisor === 0) {
      factors.push(divisor);
      n /= divisor;
    } else {
      divisor++;
    }
  }
  return factors;
}
console.log(primeFactors(60)); // [2, 2, 3, 5]
```

---

### **Q61: Check Perfect Number**

**Problem:** Check if sum of divisors equals the number.

**Solution 1 - Built-in Methods:**
```javascript
function isPerfect(n) {
  const divisors = [];
  for (let i = 1; i < n; i++) {
    if (n % i === 0) divisors.push(i);
  }
  return divisors.reduce((a, b) => a + b, 0) === n;
}
console.log(isPerfect(28)); // true (1+2+4+7+14=28)
```

**Solution 2 - Custom Approach:**
```javascript
function isPerfect(n) {
  let sum = 0;
  for (let i = 1; i < n; i++) {
    if (n % i === 0) sum += i;
  }
  return sum === n;
}
console.log(isPerfect(28)); // true
```

---

### **Q62: Find Square Root (Integer)**

**Problem:** Find integer square root without using sqrt().

**Solution 1 - Built-in Methods:**
```javascript
function intSqrt(n) {
  return Math.floor(Math.sqrt(n));
}
console.log(intSqrt(27)); // 5
```

**Solution 2 - Custom Approach (Binary Search):**
```javascript
function intSqrt(n) {
  if (n === 0) return 0;
  let left = 1, right = n;
  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    if (mid * mid === n) return mid;
    if (mid * mid < n) left = mid + 1;
    else right = mid - 1;
  }
  return right;
}
console.log(intSqrt(27)); // 5
```

---

### **Q63: Count Primes up to N**

**Problem:** Count all prime numbers less than n.

**Solution 1 - Built-in Methods:**
```javascript
function countPrimes(n) {
  const sieve = new Array(n).fill(true);
  sieve[0] = sieve[1] = false;
  for (let i = 2; i * i < n; i++) {
    if (sieve[i]) {
      for (let j = i * i; j < n; j += i) {
        sieve[j] = false;
      }
    }
  }
  return sieve.filter(Boolean).length;
}
console.log(countPrimes(10)); // 4
```

**Solution 2 - Custom Approach:**
```javascript
function countPrimes(n) {
  let count = 0;
  for (let i = 2; i < n; i++) {
    let isPrime = true;
    for (let j = 2; j <= Math.sqrt(i); j++) {
      if (i % j === 0) {
        isPrime = false;
        break;
      }
    }
    if (isPrime) count++;
  }
  return count;
}
console.log(countPrimes(10)); // 4
```

---

### **Q64: Check if Number is Happy**

**Problem:** Happy number: sum of squares of digits eventually equals 1.

**Solution 1 - Built-in Methods:**
```javascript
function isHappy(n) {
  const seen = new Set();
  while (n !== 1 && !seen.has(n)) {
    seen.add(n);
    n = n.toString().split('').reduce((sum, d) => 
      sum + Math.pow(parseInt(d), 2), 0);
  }
  return n === 1;
}
console.log(isHappy(19)); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isHappy(n) {
  const seen = {};
  while (n !== 1 && !seen[n]) {
    seen[n] = true;
    let sum = 0;
    while (n > 0) {
      const digit = n % 10;
      sum += digit * digit;
      n = Math.floor(n / 10);
    }
    n = sum;
  }
  return n === 1;
}
console.log(isHappy(19)); // true
```

---

### **Q65: Find Fibonacci Using Matrix Exponentiation**

**Problem:** Find nth Fibonacci in O(log n).

**Solution 1 - Built-in Methods:**
```javascript
function fibMatrix(n) {
  if (n <= 1) return n;
  const multiply = (A, B) => [
    [A[0][0]*B[0][0] + A[0][1]*B[1][0], A[0][0]*B[0][1] + A[0][1]*B[1][1]],
    [A[1][0]*B[0][0] + A[1][1]*B[1][0], A[1][0]*B[0][1] + A[1][1]*B[1][1]]
  ];
  let result = [[1, 0], [0, 1]];
  let base = [[1, 1], [1, 0]];
  while (n > 0) {
    if (n % 2 === 1) result = multiply(result, base);
    base = multiply(base, base);
    n = Math.floor(n / 2);
  }
  return result[0][1];
}
console.log(fibMatrix(10)); // 55
```

**Solution 2 - Custom Approach:**
```javascript
function fibMatrix(n) {
  if (n <= 1) return n;
  function multiply(A, B) {
    return [
      [A[0][0]*B[0][0] + A[0][1]*B[1][0], A[0][0]*B[0][1] + A[0][1]*B[1][1]],
      [A[1][0]*B[0][0] + A[1][1]*B[1][0], A[1][0]*B[0][1] + A[1][1]*B[1][1]]
    ];
  }
  function power(M, p) {
    if (p === 1) return M;
    if (p % 2 === 0) {
      const half = power(M, p / 2);
      return multiply(half, half);
    }
    return multiply(M, power(M, p - 1));
  }
  const M = [[1, 1], [1, 0]];
  return power(M, n)[0][1];
}
console.log(fibMatrix(10)); // 55
```

---

### **Q66: Convert Number to Roman Numeral**

**Problem:** Convert integer to Roman numeral.

**Solution 1 - Built-in Methods:**
```javascript
function toRoman(num) {
  const values = [1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1];
  const symbols = ['M','CM','D','CD','C','XC','L','XL','X','IX','V','IV','I'];
  let result = '';
  values.forEach((val, i) => {
    while (num >= val) {
      result += symbols[i];
      num -= val;
    }
  });
  return result;
}
console.log(toRoman(1994)); // "MCMXCIV"
```

**Solution 2 - Custom Approach:**
```javascript
function toRoman(num) {
  const lookup = [
    [1000, 'M'], [900, 'CM'], [500, 'D'], [400, 'CD'],
    [100, 'C'], [90, 'XC'], [50, 'L'], [40, 'XL'],
    [10, 'X'], [9, 'IX'], [5, 'V'], [4, 'IV'], [1, 'I']
  ];
  let result = '';
  for (let i = 0; i < lookup.length; i++) {
    while (num >= lookup[i][0]) {
      result += lookup[i][1];
      num -= lookup[i][0];
    }
  }
  return result;
}
console.log(toRoman(1994)); // "MCMXCIV"
```

---

### **Q67: Catalan Number**

**Problem:** Find nth Catalan number.

**Solution 1 - Built-in Methods:**
```javascript
function catalan(n) {
  if (n <= 1) return 1;
  let result = 0;
  for (let i = 0; i < n; i++) {
    result += catalan(i) * catalan(n - i - 1);
  }
  return result;
}
console.log(catalan(5)); // 42
```

**Solution 2 - Custom Approach:**
```javascript
function catalan(n) {
  const memo = [1, 1];
  for (let i = 2; i <= n; i++) {
    memo[i] = 0;
    for (let j = 0; j < i; j++) {
      memo[i] += memo[j] * memo[i - j - 1];
    }
  }
  return memo[n];
}
console.log(catalan(5)); // 42
```

---

### **Q68: Power of a Number**

**Problem:** Calculate x raised to power n.

**Solution 1 - Built-in Methods:**
```javascript
function power(base, exp) {
  return Math.pow(base, exp);
}
console.log(power(2, 10)); // 1024
```

**Solution 2 - Custom Approach (Fast Exponentiation):**
```javascript
function power(base, exp) {
  let result = 1;
  while (exp > 0) {
    if (exp % 2 === 1) result *= base;
    base *= base;
    exp = Math.floor(exp / 2);
  }
  return result;
}
console.log(power(2, 10)); // 1024
```

---

### **Q69: Check if Number is Palindrome**

**Problem:** Check if number reads same backwards.

**Solution 1 - Built-in Methods:**
```javascript
function isPalindromeNum(n) {
  return n.toString() === n.toString().split('').reverse().join('');
}
console.log(isPalindromeNum(121)); // true
```

**Solution 2 - Custom Approach:**
```javascript
function isPalindromeNum(n) {
  if (n < 0) return false;
  let original = n, reversed = 0;
  while (n > 0) {
    reversed = reversed * 10 + n % 10;
    n = Math.floor(n / 10);
  }
  return original === reversed;
}
console.log(isPalindromeNum(121)); // true
```

---

### **Q70: Find Digit Occurrence in Range**

**Problem:** Count occurrences of digit d in range 1 to n.

**Solution 1 - Built-in Methods:**
```javascript
function countDigit(n, d) {
  let count = 0;
  for (let i = 1; i <= n; i++) {
    count += i.toString().split('').filter(x => x === d.toString()).length;
  }
  return count;
}
console.log(countDigit(25, 2)); // 9
```

**Solution 2 - Custom Approach:**
```javascript
function countDigit(n, d) {
  let count = 0;
  for (let i = 1; i <= n; i++) {
    let num = i;
    while (num > 0) {
      if (num % 10 === d) count++;
      num = Math.floor(num / 10);
    }
  }
  return count;
}
console.log(countDigit(25, 2)); // 9
```

---

### **Q71: Find All Factors of Number**

**Problem:** Find all factors of a number.

**Solution 1 - Built-in Methods:**
```javascript
function findFactors(n) {
  return Array.from({length: n}, (_, i) => i + 1).filter(i => n % i === 0);
}
console.log(findFactors(36)); // [1, 2, 3, 4, 6, 9, 12, 18, 36]
```

**Solution 2 - Custom Approach:**
```javascript
function findFactors(n) {
  const factors = [];
  for (let i = 1; i <= Math.sqrt(n); i++) {
    if (n % i === 0) {
      factors.push(i);
      if (i !== n / i) factors.push(n / i);
    }
  }
  return factors.sort((a, b) => a - b);
}
console.log(findFactors(36)); // [1, 2, 3, 4, 6, 9, 12, 18, 36]
```

---

### **Q72: Number to Words**

**Problem:** Convert number to English words.

**Solution 1 - Built-in Methods:**
```javascript
function numberToWords(num) {
  if (num === 0) return 'Zero';
  const ones = ['', 'One', 'Two', 'Three', 'Four', 'Five', 'Six', 'Seven', 
    'Eight', 'Nine', 'Ten', 'Eleven', 'Twelve', 'Thirteen', 'Fourteen', 
    'Fifteen', 'Sixteen', 'Seventeen', 'Eighteen', 'Nineteen'];
  const tens = ['', '', 'Twenty', 'Thirty', 'Forty', 'Fifty', 'Sixty', 
    'Seventy', 'Eighty', 'Ninety'];
  
  const convert = (n) => {
    if (n < 20) return ones[n];
    if (n < 100) return tens[Math.floor(n / 10)] + (n % 10 ? ' ' + ones[n % 10] : '');
    if (n < 1000) return ones[Math.floor(n / 100)] + ' Hundred' + (n % 100 ? ' ' + convert(n % 100) : '');
    if (n < 1000000) return convert(Math.floor(n / 1000)) + ' Thousand' + (n % 1000 ? ' ' + convert(n % 1000) : '');
    return convert(Math.floor(n / 1000000)) + ' Million' + (n % 1000000 ? ' ' + convert(n % 1000000) : '');
  };
  return convert(num);
}
console.log(numberToWords(1234)); // "One Thousand Two Hundred Thirty Four"
```

**Solution 2 - Custom Approach:**
```javascript
function numberToWords(num) {
  if (num === 0) return 'Zero';
  const ones = ['Zero','One','Two','Three','Four','Five','Six','Seven',
    'Eight','Nine','Ten','Eleven','Twelve','Thirteen','Fourteen',
    'Fifteen','Sixteen','Seventeen','Eighteen','Nineteen'];
  const tens = ['','','Twenty','Thirty','Forty','Fifty',
    'Sixty','Seventy','Eighty','Ninety'];
  
  function helper(n) {
    if (n < 20) return ones[n];
    if (n < 100) return tens[Math.floor(n/10)] + (n%10 ? ' '+ones[n%10] : '');
    if (n < 1000) return ones[Math.floor(n/100)]+' Hundred'+(n%100 ? ' '+helper(n%100) : '');
    if (n < 1000000) return helper(Math.floor(n/1000))+' Thousand'+(n%1000 ? ' '+helper(n%1000) : '');
    return helper(Math.floor(n/1000000))+' Million'+(n%1000000 ? ' '+helper(n%1000000) : '');
  }
  return helper(num);
}
console.log(numberToWords(1234)); // "One Thousand Two Hundred Thirty Four"
```

---

### **Q73: Find Nth Magic Number**

**Problem:** Find nth number that is power of 5 or sum of unique powers of 5.

**Solution 1 - Built-in Methods:**
```javascript
function nthMagicNumber(n) {
  let result = 0;
  let power = 5;
  while (n > 0) {
    if (n & 1) result += power;
    power *= 5;
    n >>= 1;
  }
  return result;
}
console.log(nthMagicNumber(5)); // 75
```

**Solution 2 - Custom Approach:**
```javascript
function nthMagicNumber(n) {
  let result = 0;
  let base = 5;
  while (n > 0) {
    if (n % 2 === 1) result += base;
    base *= 5;
    n = Math.floor(n / 2);
  }
  return result;
}
console.log(nthMagicNumber(5)); // 75
```

---

### **Q74: Super Pow**

**Problem:** Calculate a^b mod 1337 where b is large number.

**Solution 1 - Built-in Methods:**
```javascript
function superPow(a, b) {
  const MOD = 1337;
  let result = 1;
  a = a % MOD;
  for (let digit of b) {
    result = Math.pow(result, 10) * Math.pow(a, digit) % MOD;
  }
  return result;
}
console.log(superPow(2, [3])); // 8
```

**Solution 2 - Custom Approach:**
```javascript
function superPow(a, b) {
  const MOD = 1337;
  function powMod(base, exp) {
    let result = 1;
    base = base % MOD;
    while (exp > 0) {
      if (exp % 2 === 1) result = (result * base) % MOD;
      base = (base * base) % MOD;
      exp = Math.floor(exp / 2);
    }
    return result;
  }
  let result = 1;
  for (let i = 0; i < b.length; i++) {
    result = powMod(result, 10) * powMod(a, b[i]) % MOD;
  }
  return result;
}
console.log(superPow(2, [3])); // 8
```

---

### **Q75: Count Number of Set Bits**

**Problem:** Count 1s in binary representation.

**Solution 1 - Built-in Methods:**
```javascript
function countBits(n) {
  return n.toString(2).split('1').length - 1;
}
console.log(countBits(13)); // 3 (1101)
```

**Solution 2 - Custom Approach:**
```javascript
function countBits(n) {
  let count = 0;
  while (n > 0) {
    count += n & 1;
    n >>= 1;
  }
  return count;
}
console.log(countBits(13)); // 3 (1101)
```

---

## **SECTION 4: NESTED LOOPS & TRICKY QUESTIONS (Questions 76-100)**

---

### **Q76: Spiral Matrix**

**Problem:** Print matrix in spiral order.

**Solution 1 - Built-in Methods:**
```javascript
function spiralOrder(matrix) {
  const result = [];
  while (matrix.length) {
    result.push(...matrix.shift());
    matrix.forEach(row => result.push(row.pop()));
    if (matrix.length && matrix[0].length) {
      result.push(...matrix.pop().reverse());
      matrix.reverse().forEach(row => result.push(row.shift()));
      matrix.reverse();
    }
  }
  return result;
}
console.log(spiralOrder([[1,2,3],[4,5,6],[7,8,9]])); // [1,2,3,6,9,8,7,4,5]
```

**Solution 2 - Custom Approach:**
```javascript
function spiralOrder(matrix) {
  const result = [];
  let top = 0, bottom = matrix.length - 1;
  let left = 0, right = matrix[0].length - 1;
  
  while (top <= bottom && left <= right) {
    for (let i = left; i <= right; i++) result.push(matrix[top][i]);
    top++;
    for (let i = top; i <= bottom; i++) result.push(matrix[i][right]);
    right--;
    if (top <= bottom) {
      for (let i = right; i >= left; i--) result.push(matrix[bottom][i]);
      bottom--;
    }
    if (left <= right) {
      for (let i = bottom; i >= top; i--) result.push(matrix[i][left]);
      left++;
    }
  }
  return result;
}
console.log(spiralOrder([[1,2,3],[4,5,6],[7,8,9]])); // [1,2,3,6,9,8,7,4,5]
```

---

### **Q77: Rotate Matrix by 90 Degrees**

**Problem:** Rotate NxN matrix 90 degrees clockwise.

**Solution 1 - Built-in Methods:**
```javascript
function rotateMatrix(matrix) {
  return matrix[0].map((_, i) => matrix.map(row => row[i]).reverse());
}
console.log(rotateMatrix([[1,2],[3,4]])); // [[3,1],[4,2]]
```

**Solution 2 - Custom Approach:**
```javascript
function rotateMatrix(matrix) {
  const n = matrix.length;
  for (let i = 0; i < n; i++) {
    for (let j = i; j < n; j++) {
      [matrix[i][j], matrix[j][i]] = [matrix[j][i], matrix[i][j]];
    }
  }
  matrix.forEach(row => row.reverse());
  return matrix;
}
console.log(rotateMatrix([[1,2],[3,4]])); // [[3,1],[4,2]]
```

---

### **Q78: Search in Sorted Matrix**

**Problem:** Search for value in row and column sorted matrix.

**Solution 1 - Built-in Methods:**
```javascript
function searchMatrix(matrix, target) {
  return matrix.some(row => row.includes(target));
}
console.log(searchMatrix([[1,4],[2,5]], 4)); // true
```

**Solution 2 - Custom Approach:**
```javascript
function searchMatrix(matrix, target) {
  if (!matrix.length) return false;
  let row = 0, col = matrix[0].length - 1;
  while (row < matrix.length && col >= 0) {
    if (matrix[row][col] === target) return true;
    if (matrix[row][col] > target) col--;
    else row++;
  }
  return false;
}
console.log(searchMatrix([[1,4],[2,5]], 4)); // true
```

---

### **Q79: Pascal's Triangle**

**Problem:** Generate Pascal's triangle up to numRows.

**Solution 1 - Built-in Methods:**
```javascript
function generate(numRows) {
  const triangle = [[1]];
  for (let i = 1; i < numRows; i++) {
    const prevRow = triangle[i - 1];
    const newRow = [1];
    for (let j = 1; j < i; j++) {
      newRow.push(prevRow[j - 1] + prevRow[j]);
    }
    newRow.push(1);
    triangle.push(newRow);
  }
  return triangle;
}
console.log(generate(5)); // [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
```

**Solution 2 - Custom Approach:**
```javascript
function generate(numRows) {
  const result = [];
  for (let i = 0; i < numRows; i++) {
    const row = [1];
    for (let j = 1; j < i; j++) {
      row.push(result[i-1][j-1] + result[i-1][j]);
    }
    if (i > 0) row.push(1);
    result.push(row);
  }
  return result;
}
console.log(generate(5)); // [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
```

---

### **Q80: Plus One (Add 1 to Number Represented as Array)**

**Problem:** Add one to number represented as digit array.

**Solution 1 - Built-in Methods:**
```javascript
function plusOne(digits) {
  const num = BigInt(digits.join('')) + 1n;
  return num.toString().split('').map(Number);
}
console.log(plusOne([1,2,3])); // [1,2,4]
```

**Solution 2 - Custom Approach:**
```javascript
function plusOne(digits) {
  for (let i = digits.length - 1; i >= 0; i--) {
    if (digits[i] < 9) {
      digits[i]++;
      return digits;
    }
    digits[i] = 0;
  }
  return [1, ...digits];
}
console.log(plusOne([1,2,3])); // [1,2,4]
```

---

### **Q81: Find All Duplicates in Array (Space O(1))**

**Problem:** Find duplicates using array as hash.

**Solution 1 - Built-in Methods:**
```javascript
function findDuplicates(arr) {
  const count = {};
  return arr.filter(n => {
    count[n] = (count[n] || 0) + 1;
    return count[n] === 2;
  });
}
console.log(findDuplicates([4,3,2,7,8,2,3,1])); // [2, 3]
```

**Solution 2 - Custom Approach:**
```javascript
function findDuplicates(arr) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    const index = Math.abs(arr[i]) - 1;
    if (arr[index] < 0) {
      result.push(index + 1);
    }
    arr[index] = -arr[index];
  }
  return result;
}
console.log(findDuplicates([4,3,2,7,8,2,3,1])); // [2, 3]
```

---

### **Q82: Game of Life (In-place Update)**

**Problem:** Update game board in-place.

**Solution 1 - Built-in Methods:**
```javascript
function gameOfLife(board) {
  const m = board.length, n = board[0].length;
  const copy = board.map(row => [...row]);
  
  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      let neighbors = 0;
      for (let di = -1; di <= 1; di++) {
        for (let dj = -1; dj <= 1; dj++) {
          if (di === 0 && dj === 0) continue;
          const ni = i + di, nj = j + dj;
          if (ni >= 0 && ni < m && nj >= 0 && nj < n) {
            neighbors += copy[ni][nj];
          }
        }
      }
      if (copy[i][j] === 1) {
        board[i][j] = neighbors === 2 || neighbors === 3 ? 1 : 0;
      } else {
        board[i][j] = neighbors === 3 ? 1 : 0;
      }
    }
  }
  return board;
}
console.log(gameOfLife([[0,1],[1,0]])); // [[0,0],[0,0]]
```

**Solution 2 - Custom Approach:**
```javascript
function gameOfLife(board) {
  const dirs = [[-1,-1],[-1,0],[-1,1],[0,-1],[0,1],[1,-1],[1,0],[1,1]];
  const m = board.length, n = board[0].length;
  
  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      let count = 0;
      for (let [dx, dy] of dirs) {
        const x = i + dx, y = j + dy;
        if (x >= 0 && x < m && y >= 0 && y < n) {
          count += board[x][y] & 1;
        }
      }
      if (board[i][j] & 1) {
        if (count === 2 || count === 3) board[i][j] |= 2;
      } else if (count === 3) {
        board[i][j] |= 2;
      }
    }
  }
  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      board[i][j] >>= 1;
    }
  }
  return board;
}
console.log(gameOfLife([[0,1],[1,0]])); // [[0,0],[0,0]]
```

---

### **Q83: Longest Increasing Subsequence**

**Problem:** Find length of longest increasing subsequence.

**Solution 1 - Built-in Methods:**
```javascript
function lengthOfLIS(nums) {
  const tails = [];
  for (let num of nums) {
    const idx = tails.findIndex(t => t >= num);
    if (idx === -1) tails.push(num);
    else tails[idx] = num;
  }
  return tails.length;
}
console.log(lengthOfLIS([10,9,2,5,3,7,101,18])); // 4
```

**Solution 2 - Custom Approach:**
```javascript
function lengthOfLIS(nums) {
  const dp = new Array(nums.length).fill(1);
  for (let i = 1; i < nums.length; i++) {
    for (let j = 0; j < i; j++) {
      if (nums[j] < nums[i]) {
        dp[i] = Math.max(dp[i], dp[j] + 1);
      }
    }
  }
  return Math.max(...dp);
}
console.log(lengthOfLIS([10,9,2,5,3,7,101,18])); // 4
```

---

### **Q84: Coin Change Problem**

**Problem:** Find minimum coins to make amount.

**Solution 1 - Built-in Methods:**
```javascript
function coinChange(coins, amount) {
  const dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0;
  for (let i = 1; i <= amount; i++) {
    for (let coin of coins) {
      if (coin <= i) {
        dp[i] = Math.min(dp[i], dp[i - coin] + 1);
      }
    }
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}
console.log(coinChange([1, 2, 5], 11)); // 3
```

**Solution 2 - Custom Approach:**
```javascript
function coinChange(coins, amount) {
  const memo = {};
  function helper(remaining) {
    if (remaining === 0) return 0;
    if (remaining < 0) return -1;
    if (memo[remaining] !== undefined) return memo[remaining];
    let min = Infinity;
    for (let coin of coins) {
      const result = helper(remaining - coin);
      if (result >= 0) min = Math.min(min, result + 1);
    }
    memo[remaining] = min === Infinity ? -1 : min;
    return memo[remaining];
  }
  return helper(amount);
}
console.log(coinChange([1, 2, 5], 11)); // 3
```

---

### **Q85: Maximum Product Subarray**

**Problem:** Find contiguous subarray with maximum product.

**Solution 1 - Built-in Methods:**
```javascript
function maxProduct(arr) {
  let maxProd = arr[0], minProd = arr[0], result = arr[0];
  for (let i = 1; i < arr.length; i++) {
    const temp = maxProd;
    maxProd = Math.max(arr[i], arr[i] * maxProd, arr[i] * minProd);
    minProd = Math.min(arr[i], arr[i] * temp, arr[i] * minProd);
    result = Math.max(result, maxProd);
  }
  return result;
}
console.log(maxProduct([2, 3, -2, 4])); // 6
```

**Solution 2 - Custom Approach:**
```javascript
function maxProduct(arr) {
  let result = -Infinity;
  for (let i = 0; i < arr.length; i++) {
    let product = 1;
    for (let j = i; j < arr.length; j++) {
      product *= arr[j];
      result = Math.max(result, product);
    }
  }
  return result;
}
console.log(maxProduct([2, 3, -2, 4])); // 6
```

---

### **Q86: Partition Equal Subset Sum**

**Problem:** Check if array can be partitioned into two equal sum subsets.

**Solution 1 - Built-in Methods:**
```javascript
function canPartition(nums) {
  const total = nums.reduce((a, b) => a + b, 0);
  if (total % 2 !== 0) return false;
  const target = total / 2;
  const dp = new Set([0]);
  for (let num of nums) {
    const next = new Set(dp);
    for (let sum of dp) {
      if (sum + num === target) return true;
      next.add(sum + num);
    }
    dp.clear();
    dp.forEach(x => dp.add(x));
    next.forEach(x => dp.add(x));
  }
  return dp.has(target);
}
console.log(canPartition([1, 5, 11, 5])); // true
```

**Solution 2 - Custom Approach:**
```javascript
function canPartition(nums) {
  const total = nums.reduce((a, b) => a + b, 0);
  if (total % 2 !== 0) return false;
  const target = total / 2;
  
  function subsetSum(index, current) {
    if (current === target) return true;
    if (current > target || index >= nums.length) return false;
    return subsetSum(index + 1, current + nums[index]) || 
           subsetSum(index + 1, current);
  }
  return subsetSum(0, 0);
}
console.log(canPartition([1, 5, 11, 5])); // true
```

---

### **Q87: N-Queens Problem**

**Problem:** Place N queens on NxN board without attacking each other.

**Solution 1 - Built-in Methods:**
```javascript
function solveNQueens(n) {
  const solutions = [];
  const board = Array(n).fill(-1);
  
  function isValid(queens, row, col) {
    for (let i = 0; i < row; i++) {
      if (queens[i] === col || 
          Math.abs(queens[i] - col) === Math.abs(i - row)) {
        return false;
      }
    }
    return true;
  }
  
  function solve(queens, row) {
    if (row === n) {
      solutions.push(queens.map(q => 'Q'.repeat(1) + '.'.repeat(n - 1))
        .map((_, i) => 'Q'.repeat(queens[i] === i ? 1 : 0) + '.'));
      return;
    }
    for (let col = 0; col < n; col++) {
      if (isValid(queens, row, col)) {
        queens[row] = col;
        solve(queens, row + 1);
      }
    }
  }
  
  solve(board, 0);
  return solutions.length;
}
console.log(solveNQueens(4)); // 2
```

**Solution 2 - Custom Approach:**
```javascript
function solveNQueens(n) {
  let count = 0;
  const cols = [], diag1 = [], diag2 = [];
  
  function backtrack(row) {
    if (row === n) {
      count++;
      return;
    }
    for (let col = 0; col < n; col++) {
      if (!cols.includes(col) && 
          !diag1.includes(row - col) && 
          !diag2.includes(row + col)) {
        cols.push(col);
        diag1.push(row - col);
        diag2.push(row + col);
        backtrack(row + 1);
        cols.pop();
        diag1.pop();
        diag2.pop();
      }
    }
  }
  
  backtrack(0);
  return count;
}
console.log(solveNQueens(4)); // 2
```

---

### **Q88: Word Search in Grid**

**Problem:** Find if word exists in 2D character grid.

**Solution 1 - Built-in Methods:**
```javascript
function exist(board, word) {
  const rows = board.length, cols = board[0].length;
  
  function search(r, c, index) {
    if (index === word.length) return true;
    if (r < 0 || r >= rows || c < 0 || c >= cols || 
        board[r][c] !== word[index]) return false;
    
    const temp = board[r][c];
    board[r][c] = '#';
    const found = search(r+1,c,index+1) || search(r-1,c,index+1) ||
                  search(r,c+1,index+1) || search(r,c-1,index+1);
    board[r][c] = temp;
    return found;
  }
  
  for (let i = 0; i < rows; i++) {
    for (let j = 0; j < cols; j++) {
      if (search(i, j, 0)) return true;
    }
  }
  return false;
}
console.log(exist([["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], "ABCCED")); // true
```

**Solution 2 - Custom Approach:**
```javascript
function exist(board, word) {
  const dirs = [[0,1],[0,-1],[1,0],[-1,0]];
  
  function dfs(r, c, idx) {
    if (idx === word.length) return true;
    if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return false;
    if (board[r][c] !== word[idx]) return false;
    
    const original = board[r][c];
    board[r][c] = null;
    
    for (let [dr, dc] of dirs) {
      if (dfs(r+dr, c+dc, idx+1)) {
        board[r][c] = original;
        return true;
      }
    }
    board[r][c] = original;
    return false;
  }
  
  for (let i = 0; i < board.length; i++) {
    for (let j = 0; j < board[0].length; j++) {
      if (dfs(i, j, 0)) return true;
    }
  }
  return false;
}
console.log(exist([["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], "ABCCED")); // true
```

---

### **Q89: Sliding Window Maximum**

**Problem:** Find maximum in each sliding window of size k.

**Solution 1 - Built-in Methods:**
```javascript
function maxSlidingWindow(nums, k) {
  const result = [];
  for (let i = 0; i <= nums.length - k; i++) {
    result.push(Math.max(...nums.slice(i, i + k)));
  }
  return result;
}
console.log(maxSlidingWindow([1,3,-1,-3,5,3,6,7], 3)); // [3,3,5,5,6,7]
```

**Solution 2 - Custom Approach (Deque):**
```javascript
function maxSlidingWindow(nums, k) {
  const deque = [];
  const result = [];
  
  for (let i = 0; i < nums.length; i++) {
    while (deque.length && deque[deque.length-1] < nums[i]) {
      deque.pop();
    }
    deque.push(nums[i]);
    
    if (i >= k && nums[i - k] === deque[0]) {
      deque.shift();
    }
    
    if (i >= k - 1) {
      result.push(deque[0]);
    }
  }
  return result;
}
console.log(maxSlidingWindow([1,3,-1,-3,5,3,6,7], 3)); // [3,3,5,5,6,7]
```

---

### **Q90: LRU Cache**

**Problem:** Implement Least Recently Used Cache.

**Solution 1 - Built-in Methods:**
```javascript
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.cache = new Map();
  }
  
  get(key) {
    if (!this.cache.has(key)) return -1;
    const value = this.cache.get(key);
    this.cache.delete(key);
    this.cache.set(key, value);
    return value;
  }
  
  put(key, value) {
    if (this.cache.has(key)) this.cache.delete(key);
    this.cache.set(key, value);
    if (this.cache.size > this.capacity) {
      this.cache.delete(this.cache.keys().next().value);
    }
  }
}
const cache = new LRUCache(2);
cache.put(1, 1);
cache.put(2, 2);
console.log(cache.get(1)); // 1
```

**Solution 2 - Custom Approach:**
```javascript
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.cache = {};
    this.order = [];
  }
  
  get(key) {
    if (!(key in this.cache)) return -1;
    this.order.splice(this.order.indexOf(key), 1);
    this.order.push(key);
    return this.cache[key];
  }
  
  put(key, value) {
    if (key in this.cache) {
      this.order.splice(this.order.indexOf(key), 1);
    }
    this.cache[key] = value;
    this.order.push(key);
    if (this.order.length > this.capacity) {
      const oldest = this.order.shift();
      delete this.cache[oldest];
    }
  }
}
const cache = new LRUCache(2);
cache.put(1, 1);
cache.put(2, 2);
console.log(cache.get(1)); // 1
```

---

### **Q91: Trapping Rain Water II (2D)**

**Problem:** Calculate trapped water in 2D height map.

**Solution 1 - Built-in Methods:**
```javascript
function trapRainWater2(heightMap) {
  if (!heightMap.length) return 0;
  const m = heightMap.length, n = heightMap[0].length;
  const visited = Array(m).fill(null).map(() => Array(n).fill(false));
  const heap = [];
  
  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      if (i === 0 || i === m-1 || j === 0 || j === n-1) {
        heap.push([heightMap[i][j], i, j]);
        visited[i][j] = true;
      }
    }
  }
  
  heap.sort((a, b) => a[0] - b[0]);
  let water = 0;
  const dirs = [[0,1],[0,-1],[1,0],[-1,0]];
  let maxBorder = 0;
  
  while (heap.length) {
    const [h, x, y] = heap.shift();
    maxBorder = Math.max(maxBorder, h);
    
    for (let [dx, dy] of dirs) {
      const nx = x + dx, ny = y + dy;
      if (nx >= 0 && nx < m && ny >= 0 && ny < n && !visited[nx][ny]) {
        visited[nx][ny] = true;
        if (heightMap[nx][ny] < maxBorder) {
          water += maxBorder - heightMap[nx][ny];
        }
        heap.push([Math.max(heightMap[nx][ny], maxBorder), nx, ny]);
        heap.sort((a, b) => a[0] - b[0]);
      }
    }
  }
  return water;
}
console.log(trapRainWater2([[1,4,3,1],[3,2,2,3],[2,3,4,1]])); // 1
```

**Solution 2 - Custom Approach:**
```javascript
function trapRainWater2(heightMap) {
  if (!heightMap.length) return 0;
  const m = heightMap.length, n = heightMap[0].length;
  const leftMax = Array(m).fill(null).map(() => Array(n).fill(0));
  const rightMax = Array(m).fill(null).map(() => Array(n).fill(0));
  const upMax = Array(m).fill(null).map(() => Array(n).fill(0));
  const downMax = Array(m).fill(null).map(() => Array(n).fill(0));
  
  for (let i = 0; i < m; i++) {
    leftMax[i][0] = heightMap[i][0];
    for (let j = 1; j < n; j++) {
      leftMax[i][j] = Math.max(leftMax[i][j-1], heightMap[i][j]);
    }
    rightMax[i][n-1] = heightMap[i][n-1];
    for (let j = n-2; j >= 0; j--) {
      rightMax[i][j] = Math.max(rightMax[i][j+1], heightMap[i][j]);
    }
  }
  
  for (let j = 0; j < n; j++) {
    upMax[0][j] = heightMap[0][j];
    for (let i = 1; i < m; i++) {
      upMax[i][j] = Math.max(upMax[i-1][j], heightMap[i][j]);
    }
    downMax[m-1][j] = heightMap[m-1][j];
    for (let i = m-2; i >= 0; i--) {
      downMax[i][j] = Math.max(downMax[i+1][j], heightMap[i][j]);
    }
  }
  
  let water = 0;
  for (let i = 0; i < m; i++) {
    for (let j = 0; j < n; j++) {
      const boundary = Math.min(
        Math.min(leftMax[i][j], rightMax[i][j]),
        Math.min(upMax[i][j], downMax[i][j])
      );
      if (boundary > heightMap[i][j]) {
        water += boundary - heightMap[i][j];
      }
    }
  }
  return water;
}
console.log(trapRainWater2([[1,4,3,1],[3,2,2,3],[2,3,4,1]])); // 1
```

---

### **Q92: Alien Dictionary**

**Problem:** Find character order from sorted words.

**Solution 1 - Built-in Methods:**
```javascript
function alienOrder(words) {
  const graph = {};
  const inDegree = {};
  
  for (let word of words) {
    for (let char of word) {
      graph[char] = graph[char] || [];
      inDegree[char] = inDegree[char] || 0;
    }
  }
  
  for (let i = 0; i < words.length - 1; i++) {
    const w1 = words[i], w2 = words[i + 1];
    for (let j = 0; j < Math.min(w1.length, w2.length); j++) {
      if (w1[j] !== w2[j]) {
        graph[w1[j]].push(w2[j]);
        inDegree[w2[j]]++;
        break;
      }
    }
  }
  
  const queue = [];
  for (let char in inDegree) {
    if (inDegree[char] === 0) queue.push(char);
  }
  
  let order = '';
  while (queue.length) {
    const char = queue.shift();
    order += char;
    for (let next of graph[char]) {
      inDegree[next]--;
      if (inDegree[next] === 0) queue.push(next);
    }
  }
  
  return order.length === Object.keys(graph).length ? order : '';
}
console.log(alienOrder(["wrt","wrf","er","ett","rftt"])); // "wertf"
```

**Solution 2 - Custom Approach:**
```javascript
function alienOrder(words) {
  const adj = {};
  const inDegree = {};
  
  for (const word of words) {
    for (const char of word) {
      adj[char] = adj[char] || [];
      inDegree[char] = inDegree[char] || 0;
    }
  }
  
  for (let i = 0; i < words.length - 1; i++) {
    let minLen = Math.min(words[i].length, words[i+1].length);
    for (let j = 0; j < minLen; j++) {
      if (words[i][j] !== words[i+1][j]) {
        adj[words[i][j]].push(words[i+1][j]);
        inDegree[words[i+1][j]]++;
        break;
      }
    }
  }
  
  const queue = [];
  for (const key in inDegree) {
    if (inDegree[key] === 0) queue.push(key);
  }
  
  let result = '';
  while (queue.length) {
    const node = queue.shift();
    result += node;
    for (const neighbor of adj[node]) {
      inDegree[neighbor]--;
      if (inDegree[neighbor] === 0) queue.push(neighbor);
    }
  }
  
  return result.length === Object.keys(inDegree).length ? result : '';
}
console.log(alienOrder(["wrt","wrf","er","ett","rftt"])); // "wertf"
```

---

### **Q93: Range Sum Query 2D**

**Problem:** Query sum of submatrix efficiently.

**Solution 1 - Built-in Methods:**
```javascript
class NumMatrix {
  constructor(matrix) {
    const m = matrix.length, n = matrix[0].length;
    this.dp = Array(m + 1).fill(null).map(() => Array(n + 1).fill(0));
    for (let i = 1; i <= m; i++) {
      for (let j = 1; j <= n; j++) {
        this.dp[i][j] = matrix[i-1][j-1] + this.dp[i-1][j] + 
                         this.dp[i][j-1] - this.dp[i-1][j-1];
      }
    }
  }
  
  sumRegion(row1, col1, row2, col2) {
    return this.dp[row2+1][col2+1] - this.dp[row1][col2+1] - 
           this.dp[row2+1][col1] + this.dp[row1][col1];
  }
}
const matrix = new NumMatrix([[3,0,1],[5,6,3],[1,2,0]]);
console.log(matrix.sumRegion(1,1,2,2)); // 11
```

**Solution 2 - Custom Approach:**
```javascript
class NumMatrix {
  constructor(matrix) {
    this.matrix = matrix;
    this.m = matrix.length;
    this.n = matrix[0].length;
  }
  
  sumRegion(row1, col1, row2, col2) {
    let sum = 0;
    for (let i = row1; i <= row2; i++) {
      for (let j = col1; j <= col2; j++) {
        sum += this.matrix[i][j];
      }
    }
    return sum;
  }
}
const matrix = new NumMatrix([[3,0,1],[5,6,3],[1,2,0]]);
console.log(matrix.sumRegion(1,1,2,2)); // 11
```

---

### **Q94: Min Stack**

**Problem:** Stack that supports push, pop, top, and getMin.

**Solution 1 - Built-in Methods:**
```javascript
class MinStack {
  constructor() {
    this.stack = [];
    this.minStack = [];
  }
  
  push(val) {
    this.stack.push(val);
    this.minStack.push(Math.min(val, this.minStack[this.minStack.length-1] || Infinity));
  }
  
  pop() {
    this.stack.pop();
    this.minStack.pop();
  }
  
  top() {
    return this.stack[this.stack.length-1];
  }
  
  getMin() {
    return this.minStack[this.minStack.length-1];
  }
}
const stack = new MinStack();
stack.push(-2);
stack.push(0);
stack.push(-3);
console.log(stack.getMin()); // -3
```

**Solution 2 - Custom Approach:**
```javascript
class MinStack {
  constructor() {
    this.items = [];
  }
  
  push(val) {
    const min = this.items.length ? Math.min(val, this.getMin()) : val;
    this.items.push({val, min});
  }
  
  pop() {
    return this.items.pop().val;
  }
  
  top() {
    return this.items[this.items.length-1].val;
  }
  
  getMin() {
    return this.items[this.items.length-1].min;
  }
}
const stack = new MinStack();
stack.push(-2);
stack.push(0);
stack.push(-3);
console.log(stack.getMin()); // -3
```

---

### **Q95: Generate Parentheses**

**Problem:** Generate all valid parentheses combinations.

**Solution 1 - Built-in Methods:**
```javascript
function generateParenthesis(n) {
  const result = [];
  
  function backtrack(current, open, close) {
    if (current.length === 2 * n) {
      result.push(current);
      return;
    }
    if (open < n) backtrack(current + '(', open + 1, close);
    if (close < open) backtrack(current + ')', open, close + 1);
  }
  
  backtrack('', 0, 0);
  return result;
}
console.log(generateParenthesis(3)); // ["((()))","(()())","(())()","()(())","()()()"]
```

**Solution 2 - Custom Approach:**
```javascript
function generateParenthesis(n) {
  const result = [];
  const queue = [{str: '', open: 0, close: 0}];
  
  while (queue.length) {
    const {str, open, close} = queue.shift();
    if (str.length === 2 * n) {
      result.push(str);
      continue;
    }
    if (open < n) queue.push({str: str + '(', open: open + 1, close});
    if (close < open) queue.push({str: str + ')', open, close: close + 1});
  }
  
  return result;
}
console.log(generateParenthesis(3)); // ["((()))","(()())","(())()","()(())","()()()"]
```

---

### **Q96: Find Median from Data Stream**

**Problem:** Find median as numbers are added.

**Solution 1 - Built-in Methods:**
```javascript
class MedianFinder {
  constructor() {
    this.nums = [];
  }
  
  addNum(num) {
    this.nums.push(num);
    this.nums.sort((a, b) => a - b);
  }
  
  findMedian() {
    const mid = Math.floor(this.nums.length / 2);
    if (this.nums.length % 2 === 0) {
      return (this.nums[mid - 1] + this.nums[mid]) / 2;
    }
    return this.nums[mid];
  }
}
const mf = new MedianFinder();
mf.addNum(1);
mf.addNum(2);
console.log(mf.findMedian()); // 1.5
```

**Solution 2 - Custom Approach:**
```javascript
class MedianFinder {
  constructor() {
    this.low = [];
    this.high = [];
  }
  
  addNum(num) {
    this.low.push(num);
    this.low.sort((a, b) => b - a);
    this.high.push(this.low.shift());
    this.high.sort((a, b) => a - b);
    if (this.high.length > this.low.length) {
      this.low.push(this.high.shift());
    }
  }
  
  findMedian() {
    if (this.low.length > this.high.length) {
      return this.low[0];
    }
    return (this.low[0] + this.high[0]) / 2;
  }
}
const mf = new MedianFinder();
mf.addNum(1);
mf.addNum(2);
console.log(mf.findMedian()); // 1.5
```

---

### **Q97: Serialize and Deserialize Binary Tree**

**Problem:** Convert tree to string and back.

**Solution 1 - Built-in Methods:**
```javascript
class TreeNode {
  constructor(val) {
    this.val = val;
    this.left = null;
    this.right = null;
  }
}

function serialize(root) {
  if (!root) return 'null';
  return root.val + ',' + serialize(root.left) + ',' + serialize(root.right);
}

function deserialize(data) {
  const nodes = data.split(',');
  let index = 0;
  
  function build() {
    if (nodes[index] === 'null') {
      index++;
      return null;
    }
    const node = new TreeNode(parseInt(nodes[index++]));
    node.left = build();
    node.right = build();
    return node;
  }
  
  return build();
}

const root = new TreeNode(1);
root.left = new TreeNode(2);
root.right = new TreeNode(3);
const serialized = serialize(root);
console.log(serialized); // "1,2,null,null,3,null,null"
```

**Solution 2 - Custom Approach:**
```javascript
class TreeNode {
  constructor(val) {
    this.val = val;
    this.left = null;
    this.right = null;
  }
}

function serialize(root) {
  const result = [];
  function preorder(node) {
    if (!node) {
      result.push('#');
      return;
    }
    result.push(node.val.toString());
    preorder(node.left);
    preorder(node.right);
  }
  preorder(root);
  return result.join(',');
}

function deserialize(data) {
  const nodes = data.split(',');
  let idx = 0;
  
  function build() {
    if (nodes[idx] === '#') {
      idx++;
      return null;
    }
    const node = new TreeNode(parseInt(nodes[idx++]));
    node.left = build();
    node.right = build();
    return node;
  }
  
  return build();
}

const root = new TreeNode(1);
root.left = new TreeNode(2);
root.right = new TreeNode(3);
console.log(serialize(root)); // "1,2,#,#,3,#,#"
```

---

### **Q98: Meeting Rooms II**

**Problem:** Find minimum number of conference rooms required.

**Solution 1 - Built-in Methods:**
```javascript
function minMeetingRooms(intervals) {
  const starts = intervals.map(i => i[0]).sort((a, b) => a - b);
  const ends = intervals.map(i => i[1]).sort((a, b) => a - b);
  let rooms = 0, endIdx = 0;
  
  for (let start of starts) {
    if (start < ends[endIdx]) {
      rooms++;
    } else {
      endIdx++;
    }
  }
  return rooms;
}
console.log(minMeetingRooms([[0,30],[5,10],[15,20]])); // 2
```

**Solution 2 - Custom Approach:**
```javascript
function minMeetingRooms(intervals) {
  const events = [];
  for (const [start, end] of intervals) {
    events.push([start, 1]);
    events.push([end, -1]);
  }
  events.sort((a, b) => a[0] - b[0] || a[1] - b[1]);
  
  let maxRooms = 0, current = 0;
  for (const [, type] of events) {
    current += type;
    maxRooms = Math.max(maxRooms, current);
  }
  return maxRooms;
}
console.log(minMeetingRooms([[0,30],[5,10],[15,20]])); // 2
```

---

### **Q99: Find Median of Two Sorted Arrays**

**Problem:** Find median of two sorted arrays in O(log(m+n)).

**Solution 1 - Built-in Methods:**
```javascript
function findMedianSortedArrays(nums1, nums2) {
  const merged = [...nums1, ...nums2].sort((a, b) => a - b);
  const mid = Math.floor(merged.length / 2);
  if (merged.length % 2 === 0) {
    return (merged[mid - 1] + merged[mid]) / 2;
  }
  return merged[mid];
}
console.log(findMedianSortedArrays([1,3], [2])); // 2
```

**Solution 2 - Custom Approach:**
```javascript
function findMedianSortedArrays(nums1, nums2) {
  if (nums1.length > nums2.length) return findMedianSortedArrays(nums2, nums1);
  
  const m = nums1.length, n = nums2.length;
  let low = 0, high = m;
  
  while (low <= high) {
    const i = Math.floor((low + high) / 2);
    const j = Math.floor((m + n + 1) / 2) - i;
    
    const maxLeft1 = i === 0 ? -Infinity : nums1[i - 1];
    const minRight1 = i === m ? Infinity : nums1[i];
    const maxLeft2 = j === 0 ? -Infinity : nums2[j - 1];
    const minRight2 = j === n ? Infinity : nums2[j];
    
    if (maxLeft1 <= minRight2 && maxLeft2 <= minRight1) {
      if ((m + n) % 2 === 1) {
        return Math.max(maxLeft1, maxLeft2);
      }
      return (Math.max(maxLeft1, maxLeft2) + Math.min(minRight1, minRight2)) / 2;
    } else if (maxLeft1 > minRight2) {
      high = i - 1;
    } else {
      low = i + 1;
    }
  }
}
console.log(findMedianSortedArrays([1,3], [2])); // 2
```

---

### **Q100: Word Ladder**

**Problem:** Find shortest transformation sequence from beginWord to endWord.

**Solution 1 - Built-in Methods:**
```javascript
function ladderLength(beginWord, endWord, wordList) {
  const wordSet = new Set(wordList);
  if (!wordSet.has(endWord)) return 0;
  
  let queue = [beginWord];
  let level = 1;
  
  while (queue.length) {
    const nextQueue = [];
    for (let word of queue) {
      for (let i = 0; i < word.length; i++) {
        for (let c = 'a'; c <= 'z'; c++) {
          const newWord = word.slice(0, i) + c + word.slice(i + 1);
          if (newWord === endWord) return level + 1;
          if (wordSet.has(newWord)) {
            nextQueue.push(newWord);
            wordSet.delete(newWord);
          }
        }
      }
    }
    queue = nextQueue;
    level++;
  }
  return 0;
}
console.log(ladderLength("hit", "cog", ["hot","dot","dog","lot","log","cog"])); // 5
```

**Solution 2 - Custom Approach:**
```javascript
function ladderLength(beginWord, endWord, wordList) {
  const wordSet = new Set(wordList);
  if (!wordSet.has(endWord)) return 0;
  
  const queue = [[beginWord, 1]];
  const visited = new Set([beginWord]);
  
  while (queue.length) {
    const [word, level] = queue.shift();
    
    for (let i = 0; i < word.length; i++) {
      const original = word[i];
      for (let c = 97; c <= 122; c++) {
        const newChar = String.fromCharCode(c);
        if (newChar === original) continue;
        
        const newWord = word.slice(0, i) + newChar + word.slice(i + 1);
        
        if (newWord === endWord) return level + 1;
        
        if (wordSet.has(newWord) && !visited.has(newWord)) {
          visited.add(newWord);
          queue.push([newWord, level + 1]);
        }
      }
    }
  }
  return 0;
}
console.log(ladderLength("hit", "cog", ["hot","dot","dog","lot","log","cog"])); // 5
```

---

## **VERIFICATION**

To verify: 100 questions with 200 solutions (2 per question).

```bash
# Count questions (Q1 to Q100)
grep -c "^### **Q" ~/Documents/js-concept/javascript-100-questions.md

# Count solutions
grep -c "^\*\*Solution" ~/Documents/js-concept/javascript-100-questions.md
```

Expected output:
- Questions: 100
- Solutions: 200

---

*Total: 100 Questions | 200 Solutions*
