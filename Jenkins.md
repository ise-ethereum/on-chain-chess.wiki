# Jenkins

Our [Jenkins](https://jenkins.io/) instance is available here: http://ise.filesmania.de:8080  
Your can login via OAuth with your GitHub credentials and will get access rights depending on our access to the repository.

## Tests

Jenkins will automatically trigger the tests after each commit and pull request.  
Tests are basically executed with this command: ```npm run test-testrpc```

If you want to trigger the tests manually, you can do this on the [Jenkins page](http://ise.filesmania.de:8080), too.

To rerun tests for a pull request, just mention ```Jenkins``` in a comment for this pull request.