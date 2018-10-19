Testing! The biggest joy of development. The backend has all tests run when pushed to GitHub via CircleCI. Before pushing, run `npm test` to run the tests locally. All tests should pass before making a pull request.  

[Here](http://www.albertgao.xyz/2017/05/24/how-to-test-expressjs-with-jest-and-supertest/) is information about testing with Express, Jest, and Supertest. All tests must be in the folder '\_\_tests__'. When you make a pull request, CircleCI will automagically run all the tests. Pull requests cannot be made unless all tests pass.
