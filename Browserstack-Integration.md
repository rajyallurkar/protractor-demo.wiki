Integration of Protractor with BrowserStack involves updating the config file with BrowserStack Hub URL and credentials.

```
exports.config = {
  'seleniumAddress': 'http://hub-cloud.browserstack.com/wd/hub',

  'capabilities': {
    'browserstack.user': 'username',
    'browserstack.key': 'password',
    'browserName': 'chrome'
  }
};
```

Run your test on BrowserStack using following command:


> protractor conf/single.conf.js


## Builds and projects

Keep track of all your automated tests using the build and project capabilities. Group your tests into builds, and builds further into projects.

```
exports.config = {
  'seleniumAddress': 'http://hub-cloud.browserstack.com/wd/hub',

  'capabilities': {
    'browserstack.user': 'username',
    'browserstack.key': 'password',
    'build': 'versioning',
    'project': 'projectname'
  }
};
```

## Self-signed certificates

To avoid invalid certificate errors while testing on BrowserStack Automate, set the acceptSslCerts capability in your test to true.

> 'acceptSslCerts': true


### Debugging

## Logs
To enable logs, set the BrowserStack custom capability browserstack.debug to true.

> 'browserstack.debug': true

## Video recording
Videos are recorded for every BrowserStack Automate test.

> 'browserstack.video': false


