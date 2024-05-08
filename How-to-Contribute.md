## Getting Started

Thank you for choosing our Discord bot! Follow the steps below to set up and run the bot on your local machine.

## Prerequisites

Before getting started, ensure you have the following installed on your machine:
- [Node.js](https://nodejs.org/) (version 18 or higher)
- [npm](https://www.npmjs.com/) (usually comes with Node.js installation)
<details><summary>Installing via NVM</summary>

 - After [installing nvm](https://github.com/nvm-sh/nvm/), run:
  - `nvm install node`
  - `nvm use node`
</details>

<details><summary>Installing via Node.js website</summary>

Go to [Node.js download](https://nodejs.org/en/download) and pick your preferred download option.
</details>

You may also want to run an [LSP](https://microsoft.github.io/language-server-protocol/) which will provide type definitions amongst other benefits.

<details><summary>LSP on Visual Studio Code</summary>

This article is a stub. Someone with knowledge please fill this up.
</details>

<details><summary>LSP on Editors Which Are Not Visual Studio Code</summary>

Install the [Typescript LSP](https://github.com/typescript-language-server/typescript-language-server). Run:
```bash
npm -g install typescript-language-server typescript
```
</details>

## Installation
#### Forking the Repository
1. Fork this repository to your own account. The `Fork` button is in the top right corner in the repository homepage, next to `Watch` and `Star`.

2. You will be brought to a page titled `Create a new fork`. Click the `Create fork` button on the bottom right.

3. Clone the forked repository to your local machine. In your forked repository homepage, there should be a green `Code` button. Click it and select one of the possible ways to clone the repository.

4. Navigate to the project directory:
    ```bash
    cd discordbot
    ```

5. Install dependencies:
    ```bash
    npm install
    ```

#### Setting Up the Environment Variables
1. Create an empty `.env` file in the project's root directory (where the `.gitignore` file is)

2. Our goal is to make the `.env` file look something like this:

    ```env
    BOT_TOKEN=SOMEVERYLONGSTRING
    CLIENT_ID=SOMEVERYLONGSTRING
    NIGHT_API_KEY=SOMEVERYLONGSTRING
    ```

3. To get the values, first go to the [Application Developer Portal](https://discord.com/developers/applications) and click on `New Application`.
4. You will now be in the bot application page. Under `SETTINGS` in the left panel, click `Bot`, then click `Reset Token`.

5. This will be your `BOT_TOKEN`. Copy it into your `.env` file.

6. Scroll down to `Privileged Gateway Intents` and enable all options.

7. Click on `OAuth2` in the left panel. You will find `CLIENT ID` under `Client Information`. Copy it into `CLIENT_ID` in your `.env` file.

8. Check the pinned messages in our Discord's project channel under `#project-collaborations` for the `NIGHT_API_KEY`, then copy it into your `.env` file.

9. Go back to the Discord Developer Portal.

10. Under `Installation`, set the Authorization Methods to `Guild Install`.

11. Under `Install Link`, click on the dropdown and select `Discord Provided Link`.

12. Under Default Install Settings, set the Guild Install scopes to `applications.commands` and `bot`, with permissions set to `Administrator`.

13. Now use the `Discord Provided Link` to add your bot to the server!

> [!NOTE]
> Do not share the contents of your `.env` file!

## Making Changes
#### Making a new branch
- Make a new branch by typing in the terminal:
  ```bash
  git checkout -b <branch-name>
  ```

- Branch names should follow the branch naming convention of git.

  _For example:_ `feat/add-emoji-support`.

  Check out this [article](https://medium.com/@shinjithkanhangad/git-good-best-practices-for-branch-naming-and-commit-messages-a903b9f08d68) for more information.

- Check the branches that you have and the branch you are currently on with
  ```bash
  git branch
  ```

#### Adding a New Command

- If you're adding a new command, create a new TypeScript file for the command in the `src/commands` folder.
- Update the `index.ts` file in the `src/commands` folder to include the new command.

#### Testing Changes

- Run the bot in development mode using the following command:
  ```bash
  npm run command; npm run dev
  ```

- Test your changes thoroughly to ensure they work as expected. Interact with the bot in your Discord server to verify the functionality of your changes.

<details><summary>Alias commands to make your life easier</summary>

```bash
alias rdev="npm run command; npm run dev"
```
</details>

#### Formatting your code
This project will be utilizing `prettier`, which will automatically format your code.

Check out this [article](https://www.digitalocean.com/community/tutorials/how-to-format-code-with-prettier-in-visual-studio-code) for a really informative way of using prettier and tutorial on how to install and format in Visual Studio Code.

At the root of the project, there will be a .prettierrc file which will determine the coding style of this project, and ensure that every code written and committed will look correct.

For those not using Visual Studio Code, run in the terminal:
```
npx prettier . --write
```

#### Committing Changes

Once you're satisfied with your changes, commit them with descriptive commit messages. Make sure to follow the [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) format if possible.

## Pushing Changes to the Repository
In order for your changes to apply, you will have to create Pull Requests! You can read more about it in this [Tutorial](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).

#### Updating your forked repository
- Go to your forked repository homepage on GitHub. If there are new updates, it should have a line that says
    ```
    This branch is _ commits behind 42-Piscine-Batch-4/discordbot:main
    ```
    if there are any new updates. If so, ensure that you have selected the `main` branch in the top left, then `Sync fork` below the message.

#### The Roby Workflow(TM) to create a pull request
1. `git checkout main` - Go to main branch for the most updated released version.
2. `git pull` - Ensure that the main branch is updated with the latest changes.
3. `git checkout <branch-name>` - Go to the branch with the new changes.
4. `git fetch && git merge origin/main` - Merge the changes with the remote version of
   the `main` branch and fix any merge conflicts along the way.
5. Git will show which files have merge conflicts. Open the files with a preferred editor to fix the merge conflicts.
6. Remember to run `prettier` again, just to be sure.
7. `git push origin <branch-name>` - Push the changes to the remote, the branch will then be uploaded to GitHub.
8. Create pull request - In your forked repository homepage, there should now be a notification that says
    ```
    <branch-name> had recent pushes _ ago
    ```
9. Click `Compare & pull request`. You will be brought to a page called `Comparing changes`.
10. The grey box should be in this format:
    ```
    base repository: 42-Piscine-Batch-4/discordbot base:main <- head repository: <username>/discordbot compare: <branch-name>
    ```
    Make changes to the title and description as you see fit, then click `Create pull request` below.
11. Wait for approval.
12. Done!

## Conclusion
Thank you for contributing to our Discord bot project! Your contributions help improve the bot for all users. If you have any questions or need assistance, feel free to reach out to the project maintainers.

## Happy coding!
All the best!
Good luck with coding! Feel free to ask any team members for information if you're confused about anything.