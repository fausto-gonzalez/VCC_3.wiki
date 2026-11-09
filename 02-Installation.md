# Pizza Planet Express — Installation

**Page 2 of 4 · Setup in VS Code on macOS**

[1. Home](https://github.com/fausto-gonzalez/VCC_3/wiki/Home) | [2. Installation](https://github.com/fausto-gonzalez/VCC_3/wiki/02-Installation) | [3. Usage](https://github.com/fausto-gonzalez/VCC_3/wiki/03-Usage) | [4. Contributing & Credits](https://github.com/fausto-gonzalez/VCC_3/wiki/04-Contributing-and-Credits)

## On this page

- [Pizza Planet Express — Installation](#pizza-planet-express--installation)
  - [On this page](#on-this-page)
  - [Requirements](#requirements)
  - [Animated gif showing the Installations steps](#animated-gif-showing-the-installations-steps)
  - [Clone the repository in VS Code](#clone-the-repository-in-vs-code)
  - [Start the project](#start-the-project)
  - [Verify the setup](#verify-the-setup)
  - [Troubleshooting](#troubleshooting)

## Requirements

- macOS, since the launch command below uses `open`.
- Visual Studio Code installed.
- Git installed.
- A web browser and an internet connection to clone the repository.

**Repository:** [fausto-gonzalez/VCC_3](https://github.com/fausto-gonzalez/VCC_3)

## Animated gif showing the Installations steps

![Installation steps](installation.gif)

## Clone the repository in VS Code

1. Open **Visual Studio Code**.
2. Open the Command Palette with **Command + Shift + P**.
3. Type **Git: Clone** and select it.
4. Paste the repository URL and press **Enter**:

   ```text
   https://github.com/fausto-gonzalez/VCC_3
   ```

5. Choose the local parent folder where you want to save the project. Git creates a folder named **VCC_3** inside it.
6. When cloning finishes, select **Open** to open the cloned repository in VS Code.
7. Confirm that the Explorer panel shows the **VCC_3** project and its `index.html` file.

## Start the project

1. With **VCC_3** open in VS Code, select **Terminal → New Terminal**.
2. Make sure the terminal is in the **VCC_3** folder containing `index.html`. You can check the current location and its files with:

   ```bash
   pwd
   ls
   ```

3. Type the following command in VS Code's terminal panel and press **Enter**:

   ```bash
   open index.html
   ```

The project opens in your default web browser. This command opens the local HTML file directly; no Python server is needed for this launch method.

After editing and saving project files in VS Code, refresh the browser to see your changes.

## Verify the setup

1. Confirm that the Pizza Planet Express home page opens in the browser.
2. Check that styles and images load correctly.
3. Test the available navigation and implemented interactions.
4. Follow the [usage guide](https://github.com/fausto-gonzalez/VCC_3/wiki/03-Usage) to explore the intended customer journey.

## Troubleshooting

| Problem | Suggested action |
| --- | --- |
| Git is not available in VS Code | Confirm Git is installed by running `git --version` in the terminal, then restart VS Code if necessary |
| Cloning fails | Check the internet connection, repository URL, and your access to the repository |
| The terminal cannot find `index.html` | Make sure the terminal is inside the cloned `VCC_3` folder containing the file; use `pwd` and `ls` to check |
| `open` is not recognized | These instructions use the macOS `open` command; run them in the terminal on your Mac |
| Images or styles are missing | Check the file paths and confirm all project files were cloned |
| Changes do not appear | Save the files in VS Code, then refresh the browser |
| A feature fails when opened as a local file | Check the browser console; features that require HTTP requests or a backend may need a local server |

---

**Previous:** [← 1. Home](https://github.com/fausto-gonzalez/VCC_3/wiki/Home)  
**Next:** [3. Usage →](https://github.com/fausto-gonzalez/VCC_3/wiki/03-Usage)
