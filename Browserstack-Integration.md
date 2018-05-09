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

***
> protractor conf/single.conf.js