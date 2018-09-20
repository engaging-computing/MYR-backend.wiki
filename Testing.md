Testing! The biggest joy of development. The backend has some very basic automated testing via CircleCI. If it compiles, it passes.  

[Here](http://www.albertgao.xyz/2017/05/24/how-to-test-expressjs-with-jest-and-supertest/) is information about testing with Express, Jest, and Supertest. All tests must be in the folder '__tests__'. When you make a pull request, CircleCI will automagically run all the tests. Pull requests cannot be made unless all tests pass.
