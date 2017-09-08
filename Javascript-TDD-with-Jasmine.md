
Jasmine is a behavior-driven development framework for testing JavaScript code.

It does not depend on any other JavaScript frameworks. It does not require a DOM. And it has a clean, obvious syntax so that you can easily write tests.

> [Jasmine 2.0][Jasmine 2.0]


There are two ways to execute tests.

Output on HTML
--------------

Install [Node.js][Node.js] and then execute:

```sh
npm install -g grunt-cli
npm install
npm start
```

Alternatively you can use [Yarn](https://yarnpkg.com/lang/en/).

```sh
yarn global add grunt-cli
yarn install
yarn start
```

Open you favorite browser and link to [http://127.0.0.1:8000/](http://127.0.0.1:8080/).

Output on Console
-----------------

Grunt and Grunt plugins are installed and managed via npm, the [Node.js][Node.js] package manager.

In order to get started, you'll want to install Grunt's command line interface (CLI) globally.

You may need to use sudo (for OSX, \*nix, BSD etc) or run your command shell as Administrator (for Windows) to do this.

```sh
npm install -g grunt-cli
npm install
npm test
```

Alternatively you can use [Yarn](Yarn).

```sh
yarn global add grunt-cli
yarn install
yarn test
```


Continuous Integration with travis-ci.org
-----------------------------------------

[Travis CI][Travis CI] is a hosted, distributed continuous integration service used to build and test software projects hosted at GitHub.

In order to use Travis CI with your JavaScript projects you must use output on console instead of the html.

* Click on `+` sign to add new repository.
* Login with your Github credentials.
* Select the repository.
* Update your `package.json` adding:

```json
"scripts": {
  "test": "grunt test"
},
```

* Add a `.travis.yml` file to your repository to tell Travis CI what to build:

```yaml
language: node_js
node_js:
  - "6"
before_script:
  - npm install -g grunt-cli

```

* *note*: `npm install` and `npm test` are automatically executed by Travis CI.
* Commit and push your changes.

That's it!


[Test driven_development]: http://en.wikipedia.org/wiki/Test-driven_development

[Jasmine 2.0]: http://jasmine.github.io/2.0/introduction.html

[Dave Thomas]: http://en.wikipedia.org/wiki/Dave_Thomas_(programmer)
[The Pragmatic Programmer]: http://en.wikipedia.org/wiki/The_Pragmatic_Programmer
[21 different katas]: http://codekata.com/
[Kata_(programming)]: http://en.wikipedia.org/wiki/Kata_(programming)

[Node.js]: http://nodejs.org

[Yarn]: https://yarnpkg.com/lang/en/

[Travis CI]: https://travis-ci.org/

[Check out the wiki]: https://github.com/marcomontalbano/kata.js/wiki
