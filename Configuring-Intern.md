Intern configuration occurs through a single AMD module. If in a node.js environment, the *module identifier* of this file is specified using the `config` command-line argument; if in a browser environment, this is specified using the `config` URL parameter. For an example of a working Intern configuration, you may look at the included [example configuration file](https://github.com/theintern/intern/blob/master/tests/example.intern.js).

**Note that option names have been renamed or removed in Intern 2.** See [Changes from Intern 1](#user-content-changes-from-intern-1) for more information.

## Configuration Options

* [capabilities](#user-content-capabilities)
* [environments](#user-content-environments)
* [excludeInstrumentation](#user-content-excludeInstrumentation)
* [functionalSuites](#user-content-functionalSuites)
* [loader](#user-content-loader)
* [maxConcurrency](#user-content-maxConcurrency)
* [proxyPort](#user-content-proxyPort)
* [proxyUrl](#user-content-proxyUrl)
* [reporters](#user-content-reporters)
* [suites](#user-content-suites)
* [tunnel](#user-content-tunnel) *(New in Intern 2.0)*
* [useLoader](#user-content-useLoader)
* [webdriver](#user-content-webdriver)

#### capabilities

The default desired capabilities for all environments being tested. These capabilities can be overridden per-environment in the `environments` array. See [Selenium DesiredCapabilities](https://code.google.com/p/selenium/wiki/DesiredCapabilities) for standard Selenium capabilities; specific services such as Sauce Labs may allow additional optional capabilities to be specified. The `name` capability will be filled in with the module ID of the configuration file being used. The `build` capability will be filled in with the current commit ID from the `TRAVIS_COMMIT` environment variable automatically, if it exists.

*Default:* `{ 'idle-timeout': 60 }`

#### environments

Environments (browsers) to run integration testing against. The same options used in `capabilities` are used for each environment specified in the array. If arrays are provided for `browserName`, `version`, `platform`, or `platformVersion`, all possible options will be permuted. For example:

```js
environments: [
	{ browserName: 'chrome', version: [ '23', '24' ], platform: [ 'Linux', 'Mac OS 10.8' ] }
]
```

This will generate 4 environments: Chrome 23 on Linux, Chrome 23 on Mac OS 10.8, Chrome 24 on Linux, and Chrome 24 on Mac OS 10.8. Other capabilities options specified for an environment are not permuted, but are simply used as-is.

Each of the supported cloud testing services (see [Dig Dug](http://github.com/theintern/digdug) for a current list) uses a different set of option values when specifying capabilities. For example, Sauce Labs uses 'Windows XP' to specify the Windows XP platform while BrowserStack uses 'XP'.

| Service      | Capabilities |
|--------------|--------------|
| Sauce Labs   | http://saucelabs.com/platforms |
| BrowserStack | http://www.browserstack.com/automate/capabilities |
| TestingBot   | https://testingbot.com/support/getting-started/browsers.html |

*Default:* `[]`

#### excludeInstrumentation

A regular expression that matches the path-part of URLs (starting from the end of `proxyUrl`, excluding any trailing slash) that should not be instrumented during testing. Use this to exclude dependencies from being reported in your code coverage results. (Intern code—that is, anything that loads from `{{proxyUrl}}/__intern/`—is always excluded from code coverage results.)

As an example, `excludeInstrumentation: /^(?:dojo|jquery|sencha)\//` would prevent any code in the `dojo`, `jquery`, and `sencha` packages from being included in code coverage analysis.

*Default:* none

#### functionalSuites

An array of module IDs corresponding to individual functional test suites that you want to execute when running Intern. Functional tests are different from unit tests because they are executed on the server, not the client, so are only available when using `runner.js`.

*Default:* `[]`

#### loader

Configuration options for the AMD module loader. Any [AMD configuration options](https://github.com/amdjs/amdjs-api/wiki/Common-Config) supported by the Dojo loader can be used here. If you are testing an AMD application and need to use stub modules for testing, the `map` configuration option is the correct way to do this.

*Default:*

```js
{
	baseUrl: baseUrl,
	packages: [
		{ name: 'intern', location: internDir }
	],
	map: {
		intern: {
			dojo: 'intern/node_modules/dojo',
			chai: 'intern/node_modules/chai/chai'
		},
		'*': {
			'intern/dojo': 'intern/node_modules/dojo'
		}
    }
}
```

The default `baseUrl` on Node.js is `process.cwd()`, and in the browser is `internDir + '../../'`.

#### maxConcurrency

The maximum number of environments that should be tested simultaneously. Set this to `Infinity` to test in all environments at once. You may want to reduce this if you have a limited number of test machines available, or are using a shared Sauce Labs account.

*Default:* `3`

#### proxyPort

The port on which the instrumenting proxy will listen for requests.

*Default:* `9000`

#### proxyUrl

The URL to the proxy. You may decide to change this if you need to run the instrumenting proxy through another reverse proxy, or if your instrumenting proxy needs to be exposed on a public interface that your Selenium servers can access directly.

*Default:* `http://localhost:9000/`

#### reporters

An array of reporter names (for reporters in `intern/lib/reporters`) or complete module IDs (for custom reporters) corresponding to reporters that should be used to report test results.

*Default:* `[ 'runner' ]` or `[ 'console' ]`

#### suites

An array of module IDs corresponding to individual unit test suites that you want to execute when running Intern. This option can be overridden in most cases by specifying one or more `suites` options on the command-line.

*Default:* `[]`

#### tunnel

The string name of the [Dig Dug](https://theintern.github.io/digdug/) WebDriver tunnel class to use when using `runner.js`. Use 'NullTunnel' to connect to a WebDriver server (e.g., Selenium standalone, ChromeDriver) running on localhost.

*Default:* `'SauceLabsTunnel'`

#### useLoader

If you want to use an alternative AMD loader like RequireJS when running unit tests, provide the path to the alternative loader here, relative to the Intern directory. The `host-node` loader should be a Node.js module ID, and the `host-browser` loader should be a URL to a script file. The loader must support the `baseUrl`, `map`, and `packages` configuration options.

For example, to use RequireJS installed in your parent project:

```js
useLoader: {
  'host-node': 'requirejs',
  'host-browser': '../../node_modules/requirejs/require.js'
}
```

*Default:*
```js
{
  'host-node': 'dojo/dojo',
  'host-browser': 'node_modules/dojo/dojo.js'
}
```

#### webdriver

The WebDriver tunnel classes (given in [tunnel](#user-content-tunnel)) provide default connection parameters. The `webdriver` property can be used to override these. Available options are `hostname`, `port`, `username`, and `accessKey`.

`hostname` is the name of the WebDriver or Selenium server. To use Sauce Labs without Sauce Connect, the host should be `ondemand.saucelabs.com`. For custom Selenium 2 or Selenium 2 Grid servers, `hostname` should be the address of your server.

`username` and `accessKey` are used by the service tunnel class. Each tunnel class will also look for authentication data in environment variables if expose them in the config file is undesirable. See [Dig Dug](http://theintern.github.io/digdug) for a list of accepted environment variables.

*Default:* none

## Changes from Intern 1

| Intern 1                 | Intern 2                    |
|--------------------------|-----------------------------|
| `useSauceConnect: true`  | `tunnel: 'SauceLabsTunnel'` |
| `useSauceConnect: false` | `tunnel: 'NullTunnel'`      |
| `webdriver.host`         | `webdriver.hostname`        |

The `webdriver` option is required in Intern 1 when using `runner.js`; it is optional in Intern 2.
