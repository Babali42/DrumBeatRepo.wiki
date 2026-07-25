# Setup

- The setup can be made locally on your computer.
- [GitHub Codespace](https://docs.github.com/fr/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository) is also a possible way to set up a dev environnement in the cloud.

## Requirements :

- [Node](https://nodejs.org/fr/download) and NPM
- sbt

## Setup dev env and first launch :
```
git clone https://github.com/Babali42/DrumBeatRepo.git
cd engine/
sbt fastLinkJS
cd ../frontend/
npm install
npm start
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

## Error with chrome headless
`which chromium`

`EXPORT CHROME="//result of the previous command//"`
