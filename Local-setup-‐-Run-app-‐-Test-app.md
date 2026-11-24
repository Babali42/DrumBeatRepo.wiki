# Local setup ‐ Run app ‐ Test app

## Requirements :

- [Node](https://nodejs.org/fr/download) and NPM
- java & [sbt](https://www.scala-sbt.org/download/)

## Setup dev env and first launch :
```
git clone https://github.com/Babali42/DrumBeatRepo.git
cd engine/
sbt fastLinkJS
cd ../frontend/
npm install
npm start
```

## Open scala engine in Intellij
1. Select **File → Open**.
2. Navigate to `/engine/build.sbt`.
3. Open that file.
4. Select Open as Project if prompted.
5. Wait for sbt synchronization.

## Open scala engine in Visual Studio Code
1. Open the `/engine/` folder in VSCode
2. Cmd + Shift + P → Metals: Run Doctor.

## Frontend misc commands
### Code coverage

```
ng test --code-coverage
```
[codecov.io results](https://app.codecov.io/github/Babali42/DrumBeatRepo)

### Run architecture tests

- Architecture tests to verify we stuck to hexagonal architecture
  - domain remains independant

```
npm test-jest
```

## Error with chrome headless
`which chromium`

`EXPORT CHROME="//result of the previous command//"`

---
# Todo
## Dev env details
 Explain that two distincts IDE for frontend and engine is usually better for IDE feature (autocompletion) etc

## Plugins
Feel free to add the list of plugins which should be used in both Angular side or Scala side