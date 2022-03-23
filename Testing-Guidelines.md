## Overview

For OrgManagement, we are using Jest for all testing we do in the project. Jest allows us to write both frontend and backend test cases, make a testing suite for specific files, and also measure the coverage of our tests.

## Making a Test Suite

Tests for a file should go in the same directory that the file is in. The name of the test file should be filename.test.js. So if we are testing a file named admin.js, we will name the test file admin.test.js.

### Testing routes

For a group of tests, we have a ```describe``` function that should have the same name as the route we are testing ('/user/new'). For writing tests within the group, both get and post routes should be tested using the ```it``` function for each route. The name of the test should include whether it is a POST or GET route. Ensure that both the success and failure of calling the route is tested.

## Running tests

By running the command ```jest --coverage``` you can run all tests within the current directory, and see the code coverage as well. 