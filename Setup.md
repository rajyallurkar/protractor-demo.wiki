**Pre requisites**

1. NodeJS Installation, 

     we need to install NodeJS to install Protractor. 
     Go to the site https://nodejs.org/en/download/ and download the necessary binary files

2. Use npm to install Protractor globally with:

    `npm install -g protractor`

    This will install two command line tools, protractor and webdriver-manager. Try running protractor --version 
    to make sure it's working.

    The webdriver-manager is a helper tool to easily get an instance of a Selenium Server running. Use it to 
    download the necessary binaries with:

   `webdriver-manager update`

    Now start up a server with:

   `webdriver-manager start`

   This will start up a Selenium Server and will output a bunch of info logs. Your Protractor test will send 
   requests to this server to control a local browser. You can see information about the status of the server at 
   http://localhost:4444/wd/hub.

3. VS Code
   Code is a Free, Lightweight Tool for Editing and Debugging Web Apps. 
