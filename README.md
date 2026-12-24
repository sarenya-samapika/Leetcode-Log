# LeetCode Log

My daily log of data structures and algorithms problems, solved in Java.

**51 solutions:** 44 Easy, 6 Medium, 1 Hard

## Contents

- [Arrays and simulation](#arrays-and-simulation) (14)
- [Binary search](#binary-search) (9)
- [Cyclic sort and sorting](#cyclic-sort-and-sorting) (7)
- [Strings](#strings) (11)
- [Recursion and dynamic programming](#recursion-and-dynamic-programming) (4)
- [Maths basics](#maths-basics) (6)

## Arrays and simulation

| # | Problem | Difficulty | Approach | Solution |
| :-: | :-- | :-: | :-- | :-: |
| 1470 | [Shuffle the Array](https://leetcode.com/problems/shuffle-the-array/) | Easy | Split and interleave | [Java](leetcode_1470_shuufle_the_array.java) |
| 1480 | [Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) | Easy | In-place prefix sum | [Java](Leetcode_1480_RunningSum.java) |
| 1672 | [Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth/) | Easy | Row sums, track max | [Java](Leetcode_1672_RichestCostumer.java) |
| 1920 | [Build Array from Permutation](https://leetcode.com/problems/build-array-from-permutation/) | Easy | Index mapping | [Java](leetcode_1920_buildarray.java) |
| 1929 | [Concatenation of Array](https://leetcode.com/problems/concatenation-of-array/) | Easy | Index offset | [Java](Arrays/Leetcode_1929_Concentration.java) |
| 1389 | [Create Target Array in the Given Order](https://leetcode.com/problems/create-target-array-in-the-given-order/) | Easy | Shift and insert | [Java](leetcode_1389_targetArray.java) |
| 1431 | [Kids With the Greatest Number of Candies](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/) | Easy | Find max, then compare | [Java](leetcode_1431_kids_with_candies.java) |
| 1732 | [Find the Highest Altitude](https://leetcode.com/problems/find-the-highest-altitude/) | Easy | Prefix sum | [Java](leetcode_1732_m.java) |
| 2011 | [Final Value of Variable After Performing Operations](https://leetcode.com/problems/final-value-of-variable-after-performing-operations/) | Easy | Simulation | [Java](leetcode_2011_newOperations.java) |
| 832 | [Flipping an Image](https://leetcode.com/problems/flipping-an-image/) | Easy | 2D traversal | [Java](leetcode_832_flip_and_invert.java) |
| 1572 | [Matrix Diagonal Sum](https://leetcode.com/problems/matrix-diagonal-sum/) | Easy | 2D traversal | [Java](leetcode_1572_diagonalarray_sum.java) |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Brute force pairs | [Java](leetcode_01_twoSum.java) |
| 1365 | [How Many Numbers Are Smaller Than the Current Number](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/) | Easy | Brute force count | [Java](leetcode_1365_smaller_num.java) |
| 1512 | [Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/) | Easy | Brute force pairs | [Java](leetcode_1512_goodPair.java) |

## Binary search

| # | Problem | Difficulty | Approach | Solution |
| :-: | :-- | :-: | :-- | :-: |
| 704 | [Binary Search](https://leetcode.com/problems/binary-search/) | Easy | Classic binary search | [Java](leetcode_704_binarysearch.java) |
| 35 | [Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Easy | Insertion point | [Java](leetcode_35_returnIndexBS.java) |
| 34 | [Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | Medium | Two binary searches | [Java](leetcode_34_returnTwoIndex.java) |
| 69 | [Sqrt(x)](https://leetcode.com/problems/sqrtx/) | Easy | Search on the answer | [Java](leetcode_69_squareRoot.java) |
| 367 | [Valid Perfect Square](https://leetcode.com/problems/valid-perfect-square/) | Easy | Search on the answer | [Java](leetcode_367_isPerfectSquare.java) |
| 278 | [First Bad Version](https://leetcode.com/problems/first-bad-version/) | Easy | Boundary search | [Java](leetcode_278_badProduct.java) |
| 374 | [Guess Number Higher or Lower](https://leetcode.com/problems/guess-number-higher-or-lower/) | Easy | Classic binary search | [Java](leetcode_374_guessNum.java) |
| 744 | [Find Smallest Letter Greater Than Target](https://leetcode.com/problems/find-smallest-letter-greater-than-target/) | Easy | Ceiling with wrap-around | [Java](leetcode_744_greaterLetter.java) |
| 852 | [Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array/) | Medium | Compare neighbours | [Java](leetcode_852_peakOfArray.java) |

## Cyclic sort and sorting

| # | Problem | Difficulty | Approach | Solution |
| :-: | :-- | :-: | :-- | :-: |
| 268 | [Missing Number](https://leetcode.com/problems/missing-number/) | Easy | Bubble sort, then scan | [Java](leetcode_268_missingNum.java) |
| 287 | [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) | Medium | Cyclic sort | [Java](leetcode_287_repeatingNum.java) |
| 442 | [Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/) | Medium | Cyclic sort | [Java](leetcode_442_allRepeatingNum.java) |
| 448 | [Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) | Easy | Cyclic sort | [Java](Arrays/leetcode_448_disappearedNums.java) |
| 645 | [Set Mismatch](https://leetcode.com/problems/set-mismatch/) | Easy | Cyclic sort | [Java](leetcode_645_findingError.java) |
| 41 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | Hard | Cyclic sort | [Java](leetcode_41_findMinMissing.java) |
| 912 | [Sort an Array](https://leetcode.com/problems/sort-an-array/) | Medium | Bubble sort (to redo with merge sort) | [Java](leetcode_912_usingbubblesort.java) |

## Strings

| # | Problem | Difficulty | Approach | Solution |
| :-: | :-- | :-: | :-- | :-: |
| 14 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) | Easy | Shrinking prefix | [Java](leetcode_14_prefix.java) |
| 28 | [Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | Easy | Sliding comparison | [Java](leetcode_28_indexOfFirstOccurence.java) |
| 58 | [Length of Last Word](https://leetcode.com/problems/length-of-last-word/) | Easy | Scan from the end | [Java](leeycode_58_lengthOfLastWord.java) |
| 125 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Easy | Two pointers | [Java](leetcode_125_palindrome.java) |
| 151 | [Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/) | Medium | Scan from the end | [Java](leetcode_151_reverseWords.java) |
| 344 | [Reverse String](https://leetcode.com/problems/reverse-string/) | Easy | Two pointers | [Java](leetcode_344_reverseString.java) |
| 557 | [Reverse Words in a String III](https://leetcode.com/problems/reverse-words-in-a-string-iii/) | Easy | Split and reverse | [Java](leetcode_557_resverseWords.java) |
| 709 | [To Lower Case](https://leetcode.com/problems/to-lower-case/) | Easy | StringBuilder | [Java](leetcode_709_toLowerCase.java) |
| 1108 | [Defanging an IP Address](https://leetcode.com/problems/defanging-an-ip-address/) | Easy | StringBuilder | [Java](Leetcode_1108_VPaddress.java) |
| 1678 | [Goal Parser Interpretation](https://leetcode.com/problems/goal-parser-interpretation/) | Easy | Character parsing | [Java](leetcode_1678_changingOfWords.java) |
| 2114 | [Maximum Number of Words Found in Sentences](https://leetcode.com/problems/maximum-number-of-words-found-in-sentences/) | Easy | Count spaces | [Java](leetcode_2114_maxWords.java) |

## Recursion and dynamic programming

| # | Problem | Difficulty | Approach | Solution |
| :-: | :-- | :-: | :-- | :-: |
| 70 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | Iterative DP | [Java](leetcode_70_climbing_stairs.java) |
| 231 | [Power of Two](https://leetcode.com/problems/power-of-two/) | Easy | Recursion | [Java](leetcode_231_powerOf2.java) |
| 509 | [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | Easy | Recursion | [Java](leetcode_509_fibbonacci.java) |
| 1342 | [Number of Steps to Reduce a Number to Zero](https://leetcode.com/problems/number-of-steps-to-reduce-a-number-to-zero/) | Easy | Recursion | [Java](leetcode_1342_numberOfSteps.java) |

## Maths basics

| # | Problem | Difficulty | Approach | Solution |
| :-: | :-- | :-: | :-- | :-: |
| 9 | [Palindrome Number](https://leetcode.com/problems/palindrome-number/) | Easy | Digit extraction | [Java](leetcode_9_palindrome.java) |
| 258 | [Add Digits](https://leetcode.com/problems/add-digits/) | Easy | Digit extraction | [Java](leetcode_258_add_digits.java) |
| 1281 | [Subtract the Product and Sum of Digits of an Integer](https://leetcode.com/problems/subtract-the-product-and-sum-of-digits-of-an-integer/) | Easy | Digit extraction | [Java](leetcode_1281_SubtractProductandSum.java) |
| 1295 | [Find Numbers with Even Number of Digits](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/) | Easy | Digit counting | [Java](leetcode_1295_even_num_digits.java) |
| 2235 | [Add Two Integers](https://leetcode.com/problems/add-two-integers/) | Easy | Arithmetic | [Java](Leetcode_2235_addnumbers.java) |
| 2469 | [Convert the Temperature](https://leetcode.com/problems/convert-the-temperature/) | Easy | Arithmetic | [Java](Leetcode_2469_convertTemp.java) |

## Conventions

- Files are named `leetcode_<number>_<shortName>.java`.
- Each file holds the solution for one problem.

## Next up

- Recursion on arrays
- Merge sort for 912
- Subsets and backtracking
