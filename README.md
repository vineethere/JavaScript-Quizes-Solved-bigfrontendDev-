# JavaScript Internals: BFE.dev Quiz Solutions

Solutions to **114 [BigFrontEnd.dev](https://bigfrontend.dev/quiz) JavaScript quizzes** (Aug 2025 – Jan 2026). Each quiz shows a short snippet and asks for the exact console output. Most files record the predicted output and the reasoning behind it.

These are the questions frontend interviews use to test JavaScript fundamentals: microtask vs macrotask ordering, hoisting and the temporal dead zone, `this` binding rules, prototype lookup and type coercion.

## By topic

| Topic | Quizzes |
|---|---|
| [Event loop, Promises & async](#event-loop-promises--async) | 15 |
| [Scope, hoisting & closures](#scope-hoisting--closures) | 14 |
| [`this`, functions & arrow functions](#this-functions--arrow-functions) | 16 |
| [Prototypes, objects & classes](#prototypes-objects--classes) | 19 |
| [Arrays](#arrays) | 10 |
| [Error handling](#error-handling) | 3 |
| [Types, coercion & operators](#types-coercion--operators) | 37 |
| **Total** | **114** |

## Event loop, Promises & async

[1. Promise order](001-promise-order.js) · [2. Promise executor](002-promise-executor.js) · [3. Promise then callbacks](003-promise-then-callbacks.js) · [4. Promise then callbacks II](004-promise-then-callbacks-ii.js) · [18. Promise executor II](018-promise-executor-ii.js) · [23. Promise.all()](023-promise-all.js) · [36. Promise.prototype.finally()](036-promise-prototype-finally.js) · [47. Promise Order II](047-promise-order-ii.js) · [50. async await](050-async-await.js) · [54. setTimeout(0ms)](054-settimeout-0ms.js) · [60. postMessage](060-postmessage.js) · [81. setTimeout II](081-settimeout-ii.js) · [98. Promise executor IV](098-promise-executor-iv.js) · [103. Promise Order III](103-promise-order-iii.js) · [106. Promise.all() II](106-promise-all-ii.js)

## Scope, hoisting & closures

[5. block scope](005-block-scope.js) · [27. Hoisting I](027-hoisting-i.js) · [28. Hoisting II](028-hoisting-ii.js) · [29. Hoisting III](029-hoisting-iii.js) · [32. Hoisting IIII](032-hoisting-iiii.js) · [38. Hoisting IV](038-hoisting-iv.js) · [39. var](039-var.js) · [42. Hoisting V](042-hoisting-v.js) · [45. Hoisting VI](045-hoisting-vi.js) · [76. const](076-const.js) · [89. let](089-let.js) · [99. closure](099-closure.js) · [100. `var` vs `let`](100-var-vs-let.js) · [116. strict](116-strict.js)

## `this`, functions & arrow functions

[6. Arrow Function](006-arrow-function.js) · [12. arguments](012-arguments.js) · [19. `this`](019-this.js) · [20. name for Function expression](020-name-for-function-expression.js) · [33. `this` II](033-this-ii.js) · [41. `this` III](041-this-iii.js) · [44. Function call](044-function-call.js) · [49. `this` IV](049-this-iv.js) · [51. method](051-method.js) · [61. onClick](061-onclick.js) · [65. Function name](065-function-name.js) · [70. function](070-function.js) · [97. `this` V](097-this-v.js) · [102. Arrow Function II](102-arrow-function-ii.js) · [107. `this` VI](107-this-vi.js) · [117. `this` VII](117-this-vii.js)

## Prototypes, objects & classes

[15. instanceOf](015-instanceof.js) · [43. JSON.stringify()](043-json-stringify.js) · [48. Prototype](048-prototype.js) · [53. Prototype 2](053-prototype-2.js) · [57. non-writable](057-non-writable.js) · [58. inherit getter setter](058-inherit-getter-setter.js) · [59. override setter](059-override-setter.js) · [63. in](063-in.js) · [64. reference type](064-reference-type.js) · [73. window name](073-window-name.js) · [84. Array.prototype.sort()](084-array-prototype-sort.js) · [87. instanceOf 2](087-instanceof-2.js) · [104. Inheritance](104-inheritance.js) · [108. property key](108-property-key.js) · [114. constructor](114-constructor.js) · [118. structuredClone()](118-structuredclone.js) · [122. Iterable](122-iterable.js) · [126. Object.keys()](126-object-keys.js) · [127. JSON.stringify() II](127-json-stringify-ii.js)

## Arrays

[17. reduce](017-reduce.js) · [21. Array I](021-array-i.js) · [22. min max](022-min-max.js) · [37. push unshift](037-push-unshift.js) · [55. sparse array](055-sparse-array.js) · [72. Array length](072-array-length.js) · [74. Typed Array length](074-typed-array-length.js) · [90. array keys](090-array-keys.js) · [91. largest Array index](091-largest-array-index.js) · [113. push](113-push.js)

## Error handling

[88. try...catch](088-try-catch.js) · [120. try..catch..finally](120-try-catch-finally.js) · [125. try...catch...finally 2](125-try-catch-finally-2.js)

## Types, coercion & operators

[7. Increment Operator](007-increment-operator.js) · [8. Implicit Coercion I](008-implicit-coercion-i.js) · [9. null and undefined](009-null-and-undefined.js) · [10. Equal](010-equal.js) · [11. Implicit Coercion II](011-implicit-coercion-ii.js) · [13. Operator precedence](013-operator-precedence.js) · [14. Addition vs Unary Plus](014-addition-vs-unary-plus.js) · [16. parseInt](016-parseint.js) · [24. Equality & Sameness](024-equality-sameness.js) · [25. zero](025-zero.js) · [26. true or false](026-true-or-false.js) · [30. Equal II](030-equal-ii.js) · [31. Math](031-math.js) · [34. precedence](034-precedence.js) · [35. Implicit Coercion III](035-implicit-coercion-iii.js) · [46. Implicit Coercion IV](046-implicit-coercion-iv.js) · [56. to primitive](056-to-primitive.js) · [66. comma](066-comma.js) · [67. if](067-if.js) · [68. if II](068-if-ii.js) · [69. undefined](069-undefined.js) · [75. meaningless calculation](075-meaningless-calculation.js) · [77. parseInt 2](077-parseint-2.js) · [79. Equal III](079-equal-iii.js) · [83. Plus Plus](083-plus-plus.js) · [92. NaN](092-nan.js) · [93. string](093-string.js) · [94. emoji](094-emoji.js) · [95. number format](095-number-format.js) · [96. comparison](096-comparison.js) · [101. Equal IV](101-equal-iv.js) · [105. typeof](105-typeof.js) · [109. isNaN()](109-isnan.js) · [111. falsy](111-falsy.js) · [112. Symbol](112-symbol.js) · [115. parseInt II](115-parseint-ii.js) · [124. comma 2](124-comma-2.js)
