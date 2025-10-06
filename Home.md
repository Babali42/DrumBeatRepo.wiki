## Requirements :

- [Node](https://nodejs.org/fr/download)

## Setup dev env :
```
git clone https://github.com/Babali42/DrumBeatRepo.git
cd frontend/
npm install
```

## Launch app

```
npm start
```

## Run tests
- Angular karma test
  - component tests

```
npm test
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
