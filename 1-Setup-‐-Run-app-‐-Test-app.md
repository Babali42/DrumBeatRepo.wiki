# Setup

- The setup can be made locally on your computer.
- [GitHub Codespace](https://docs.github.com/fr/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository) is also a possible way to set up a dev environnement in the cloud.

## Requirements :

- [Node](https://nodejs.org/fr/download) and NPM

## Setup dev env :
```
git clone https://github.com/Babali42/DrumBeatRepo.git
cd frontend/
npm install
```

## Setup dev env on github codespace :

Add this in frontend/karma.conf.js
````json
    customLaunchers: {
      ChromeHeadlessNoSandbox: {
        base: 'ChromeHeadless',
        flags: ['--no-sandbox', '--disable-gpu', '--disable-dev-shm-usage']
      }
    },
    browsers: ['ChromeHeadlessNoSandbox'],
````

## Launch app

```
npm start
```

## Run angular tests
- Angular karma test
  - component tests


```
npm test
```

It may be required to add the path to a chrome browser like this :
```
export CHROME_BIN=/snap/bin/chromium
npm test
```


## Run vitest tests
- Pure typeScript tests

```
npm vitest
```

## Code coverage

```
ng test --code-coverage
```
[codecov.io results](https://app.codecov.io/github/Babali42/DrumBeatRepo)

## Run architecture tests

- Architecture tests to verify we stuck to hexagonal architecture
  - domain remains independant

```
npm test-jest
```
