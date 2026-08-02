 Update playwright.config.ts in the following ways. 
 Make it start a local dev server for testing. 
 Use the local base URL from the dev server for the tests. 
 Use localhost instead of 127.0.0.1 in the URL, and make sure to use the front-end port in this URL. 
 Configure the project to run only the Chromium browser project. 
 
 
 Write a Playwright test that logs into BuggyBoard and creates a new bug. 
 Use the credentials from users.json. 
 Go to the login page, fill username and password, submit, then click new bug and fill in the form. 
 Save this test script to the tests folder.