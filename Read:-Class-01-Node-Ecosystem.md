**TDD**: Test Driven Development, is an approach to writing software where you write tests before you write application code. Some advantages of TDD are that it encourages the developer to think more, makes debugging easier, and makes coding more fun. 
The basic steps of TDD are: 
1. Red: write a test and make sure it fails.
2. Green: write the simplest, easiest possible code to make the test pass.
3. Refactor: optimize and/or simplify the application code.

* Before you write a test, you have to have atleast some idea of what you want to achieve and how you will structure your code. 

TDD encourages the developer to write tests, and write smaller, easier-to-understand units of code. 

**Building a JavaScript and Node.js Project**
* The easiest way to specify Node.js versions is to use one or more of the latest releases in your .travis.yml. 
* Your repository can contain a .nvmrc file in the repo root to specify which single version of Node.js to run your tests against.
* The default build script for projects using nodejs is "npm test". 
* Travis CI uses npm or yarn to install your project dependencies. 
* Tracis CI detects use of yarn. Yarn caches every package it downloads so it never needs to download it again. It also parallelizes operations to maximize resource utilization so install times are very fast.