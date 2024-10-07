# Getting Started: How to Use This Discord Bot Template

This guide will walk you through the steps to create your own Discord bot using this template. By following the steps below, you'll have your own repository set up and ready to code.

---

## Preparations

Before you start coding your bot, you'll need to create a Discord bot application and install Node.js on your machine. Follow the steps below:

### 1. Create a Discord Bot Application

1. Go to the [Discord Developer Portal](https://discord.com/developers).
2. Click **"New Application"**.
3. Enter a name for your bot and click **"Create"**.
4. In the left sidebar, go to **"Bot"** and click **"Add Bot"**.
5. Confirm by clicking **"Yes, do it!"** to create your bot.
6. Under **"Token"**, click **"Copy"** to save your bot token. (You’ll need this later when configuring the bot).

**Note**: Keep your bot token safe and private, as anyone with access to it can control your bot.

---

### 2. Install Node.js

1. Go to the official [Node.js website](https://nodejs.org) and download the latest version (LTS is recommended).
2. Begin the installation process by running the installer.
3. During installation, make sure to **tick the box** that says:
   - **"Automatically install the necessary tools"**.
   - **Note**: This will also install Chocolatey, a package manager for Windows. A new window will pop up after installation to complete the setup.
4. Follow the prompts and allow the tools to be installed.

---

Once Node.js is installed and your Discord bot application is set up, you can move on to cloning the template repository and configuring your bot. 

---

## Step 1: Create a New Repository from the Template

1. **Use this template**:
   - Click the [**Use this template**](https://github.com/new?template_name=discord-bot-js&template_owner=DemirK2) button on this repository's page.
   
2. **Create a new repository**:
   - In the "**Repository name**" field, enter the desired name for your project (this will be the name of your bot's repository).
   - Make sure "**Include all branches**" is **unticked**.

3. **Set visibility**:
   - Tick "**Private**" (recommended):
     - This will make your bot's code private, which is more secure for sensitive information like your bot token.
     - If you decide to make the repository public later, ensure that sensitive details like your bot token are secured.

4. **Create the repository**:
   - Click "**Create repository**" to generate your own version of the bot template.

---

## Step 2: Clone the Repository to Your Local Machine

1. **Open the repository**:
   - After your repository is created, go to the repository's page.

2. **Clone using GitHub Desktop**:
   - Click on the "**Code**" button (near the top of the page).
   - Choose "**Open with GitHub Desktop**" (you must have [GitHub Desktop](https://github.com/apps/desktop) installed).
   - Choose a **local destination** on your computer where the files will be stored.
   - Click "**Clone**".

---

## Step 3: Open in Visual Studio Code (or Another Code Editor)

1. **Open the project in a code editor**:
   - Once cloned, click "**Open in Visual Studio Code**" (or use any other code editor of your choice).
   - This will open the repository's files in your preferred editor.

2. **Start coding**:
   - You're all set! From here, you can begin making changes and coding your bot.

---

## Step 4: Final Steps Before Running the Bot

1. **Set the bot prefix**:
   - Open `config.json` and set the **prefix** by entering the desired bot prefix in the `"prefix"` field.

2. **Set the bot ID**:
   - Go to [Discord Developer Portal](https://discord.com/developers), find your bot application, and copy the **Bot ID**.
   - Paste the Bot ID in the `"botID"` field in `config.json`.

3. **Set the bot token**:
   - In the same developer portal, go to the **Bot** section, and copy the **Bot Token**.
   - Paste the Bot Token in the `"botToken"` field in `config.json`.

4. **Set the owner ID**:
   - Enable **Developer Mode** on Discord (Settings > Advanced > Developer Mode).
   - Right-click on your Discord user profile and copy your **Discord ID**.
   - Paste this ID in the `"ownerID"` field in `config.json`.

5. **Run the bot**:
   - Open the command prompt (cmd) in your bot's local directory and run:
     ```bash
     npm start
     ```
     This will install the required dependencies and start the bot automatically when done.
