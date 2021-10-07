# Setup program
With Setup.js program, user can initialize and configure settings for kaupunki-taskussa PWA.
Run Setup.js by writing **npm run setup** in terminal.
Setup program will guide user thru installation.

## Why Setup.js
Setup will generate PathRouter.js and settings.json files which are necessary for project to run. PathRouter is responsible for keeping UI in sync with URL and settings.json will include project and module settings. With this tool, user can configure what modules or external urls PWA uses and what kind of settings project has, setup.js makes project initializing easy.

## How to use

Run Setup.js in terminal with command: **npm run setup**

_If project already have settings.json with important information, remember to backup settings.json file before Setup.js program ends. Setup.js will overwrite existing file._

Read messages on terminal and answer questions.

**_Keep in mind that program only checks if answer is Y or y and if user type something else program will automatically assume that user means n (no)._**

First step is determinate external urls, then program will go thru ./src/modules folder and ask if user wants to include module to project. Modules may have complicated settings so read prompts carefully.