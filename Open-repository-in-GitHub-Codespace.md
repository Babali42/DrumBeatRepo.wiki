# Why GitHub Codespace ?

It provide fully working IDE in a cloud environment so you do not have to setup your local computer.

It requires to have a fork repo and a GitHub accounts.

(I do not know others cloud based dev env solution, feel free to reach me if you have got some ideas)

# First : choose your target environment

If you want to add a json beat, update some html/ts/css refer to **Frontend codespace** part.

If you want to write domain logic (sequencer commands), or new way to read json files refer to **Engine codespace** part.



## Frontend codespace

1. Fork the repo
2. Click the **Code** button
3. Click **Create codespace on** _branch_name_
<img width="429" height="382" alt="image" src="https://github.com/user-attachments/assets/3219fc6e-a995-42f7-a50b-6e954aca0823" />

4. A new tab with the codespace is opened, you'll just have to wait the setup to finish to have a working dev env

> ### What happens on startup

> - `angular-frontend`: runs `npm install` and installs Chromium (needed for Karma tests).
> - `scala-backend`: runs `sbt fastLinkJS` and stays alive.
> - The Angular dev server is forwarded on port **4200**.

> First `sbt fastLinkJS` run downloads dependencies and can take a while. The Angular app needs `frontend/engine/main.js` to exist before it runs.


## Engine codespace
1. Fork the repo
2. Click the **Code** button
3. Click the **...** button
4. Click the first **+ New with options...**
<img width="428" height="412" alt="image" src="https://github.com/user-attachments/assets/de41b1d4-4b76-4584-bce6-ec500550fd03" />

5. In the next viewin **Dev Container Configuration** select list choose **Scala Engine** 
<img width="829" height="492" alt="image" src="https://github.com/user-attachments/assets/4105b8cc-cc4f-46bf-b830-eadc9302c72e" />

6. A new tab with the codespace is opened, you'll just have to wait the setup to finish to have a working dev env