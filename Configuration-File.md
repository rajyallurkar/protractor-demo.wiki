**USING MULTIPLE BROWSER IN THE SAME TEST**

If you would like to test against multiple browsers, use the multi-capabilities configuration option.

```
'multiCapabilities': [{
    'browserName': 'Chrome'
  },{
    'browserName': 'Safari'
  },{
    'browserName': 'Firefox'
  },{
    'browserName': 'IE'
  }]
```

Protractor will run tests in parallel against each set of capabilities. Please note that if multiCapabilities is defined, the runner will ignore the capabilities configuration. For internet explorer type as ‘internet explorer’.

**SUITES IN PROTRACTOR**

A collection of test cases that are intended to be used to test a software program to show that it has some specified set of behaviors. A test suite often contains detailed instructions or goals for each collection of test cases and information on the system configuration to be used during testing.

```
suites: {
    smoke: [
        'login.spec.js',
        'someOthertest.spec.js'
    ],
    performance: [
        'someOthertest.spec.js',
        'performance/*.spec.js'
    ]
},
```

**To run all specs **

```
specs: [
    './e2e/**/*.e2e.ts'
  ],
```

**Run multiple tests in parallel on single/different browsers**

```
capabilities: {
  browserName: 'chrome',
  shardTestFiles: true,
  maxInstances: 1
}
```

shardTestFiles = true causes each spec file to run in a new browser instance. maxInstances is the max number of browsers that can be open at the same time.

