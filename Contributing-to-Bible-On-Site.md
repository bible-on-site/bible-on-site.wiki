There are many ways to contribute to the Visual Studio Code project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the [issues list](https://github.com/Microsoft/vscode/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue). Issues labeled [`help wanted`](https://github.com/bible-on-site/bible-on-site/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) are good issues to submit a PR for. Issues labeled [`good first issue`](https://github.com/bible-on-site/bible-on-site/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes please discuss with the assignee of the issue first before starting to work on the issue.

## Prerequisites

In order to download necessary tools, clone the repository, and install dependencies, you need network access.

**Note** that you should clone into a path WITHOUT spaces to avoid issues when compiling native modules.

You'll need the following tools:

- [Git](https://git-scm.com)
- [Node.JS](https://nodejs.org), version == 22.13.0
  - If using `nvm`, consider updating your default node installation with `nvm alias default <VERSION>`
- [Python](https://www.python.org/downloads/) == [3.12.3, 3.13.1]
  - Make sure `python` can run from a command line prompt without error
  - Your Python version may not come with all the proper utilities, it is recommended to install the `setuptools` package (`pip install setuptools`) otherwise you may get difficult to debug errors.
- [MySQL](https://dev.mysql.com/downloads) == 8.4

For API development, you'll also need:
- [Rust](https://www.rust-lang.org/) == 1.84.1

For App development, you'll also need:
- Android Toolset
  The easiest way to install the following is from the SDK Manager which is integrated in [Android Studio]()
  - SDK Platform - Android 15.0 ("VanillaIcCream") - API Level 35
  - SDK Tools
    - Android SDK Build-Tools - 35.0.0 + 35.0.1
    - Android SDK Command-line Tools - 17.0
    - Android Emulator - 35.3.11
    - Android Emulator hypervisor driver (installer) - 2.2.0
    - Android SDK Platform-Tools - 35.0.2
- MAUI Toolset
  - `dotnet workload install maui`

For website e2e/perf tests and API testing you'll also need:
- [Playwright](https://playwright.dev/)
  - `npx playwright install`

## Setting up development environment

- (Fork if you want to send PRs)
- Clone
- From project's root execute `npm i`
- From `./devops` execute `npm i`
- From `./devops` execute `npm run setup_dev_env`

### VSCode

- Install recommended extensions:

![image](https://github.com/user-attachments/assets/3baadb90-5a56-44bc-b109-c1de9309edf4)

### Playwright
- Install Playwright's chromium

<img width="504" height="75" alt="image" src="https://github.com/user-attachments/assets/ac703ff6-a3df-4818-b484-34e9bb33c14a" /><br>

<img width="509" height="114" alt="image" src="https://github.com/user-attachments/assets/5cc379db-28b8-4111-a69f-fe7b3a7e2414" />

- Navigate to Playwright view
<img width="185" height="49" alt="image" src="https://github.com/user-attachments/assets/20fd5634-0def-480f-8afd-a47070a5c717" />

- Hit the configs configuration button
<img width="433" height="85" alt="image" src="https://github.com/user-attachments/assets/0f5f69aa-5f1d-4c1c-b92b-6bd60de11b58" />

- Check the following configs:
<img width="517" height="138" alt="image" src="https://github.com/user-attachments/assets/ff29a7d1-9124-4562-9f55-5b5963c4dc96" />


