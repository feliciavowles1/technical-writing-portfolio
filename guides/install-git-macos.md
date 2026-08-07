# How to Install Git and Create Your First GitHub Repository on macOS

## Overview

This guide provides step-by-step instructions for first-time users to install Git, create a GitHub repository, and open the project in Visual Studio Code on macOS.

## Prerequisites

Before beginning this guide, please ensure you have the following:

- A Mac running macOS
- A stable internet connection
- Permission to install software
- A GitHub account
- Visual Studio Code 

## Install Git

1. Open Terminal.
2. Enter the following command:

   ```bash
   git --version
   ```

3. If Git is not installed, macOS displays a prompt asking you to install the Command Line Developer Tools.
4. Select **Install** and follow the prompts.
5. Allow the installation to complete.

## Verify Installation

1. In Terminal, run the following command: 

   ```bash
   git --version
   ```

2. If the installation was successful, this command will return a Git version number.

A successful installation will produce output similar to the following: 

```text
git version 2.x.x
```

## Configure Git

Git associates a name and email address with each commit.

1. Open Terminal. 
2. Configure the name associated with your Git commits by running the following command:

   ```bash
   git config --global user.name "YOUR NAME"
   ```

3. Configure the email address associated with your Git commits by running the following command:

   ```bash
   git config --global user.email "YOUR EMAIL"
   ```

**Note:** Use an email address connected to your GitHub account so GitHub can associate your commits with your account. You can also use the private `noreply` email address provided in your GitHub email settings.

## Create a GitHub Repository

Create a GitHub repository to store and track the portfolio files online.

1. Go to GitHub and sign in.
2. Select the **+** menu in the upper-right corner. 
3. Select **New repository**.
4. Enter `technical-writing-portfolio` in the **Repository name** field.
5. Enter a short description in the **Description** field if desired.
6. Select **Public** to allow other people to view the portfolio.
7. Select **Add a README file**. 
8. Select **Create repository**.

## Clone the Repository

Cloning downloads a copy of the GitHub repository to the reader's Mac.

1. Open the `technical-writing-portfolio` repository in GitHub.
2. Select **Code**.
3. Under **HTTPS**, select the copy icon beside the repository URL.
4. Open Terminal.
5. Navigate to the Documents folder using the following command.

   ```bash
   cd ~/Documents
   ```

6. Clone the repository using the following command. 

   ```bash
   git clone https://github.com/YOUR-USERNAME/technical-writing-portfolio.git
   ```

7. Wait for Git to finish downloading the repository.

**Note:** `YOUR-USERNAME` is a placeholder. Replace it with your GitHub username or paste the repository URL copied in step 3.

## Open the Repository in Visual Studio Code

This section explains how to open the cloned repository as a folder in Visual Studio Code.

1. Open Visual Studio Code
2. From the menu bar, select **File**, then **Open Folder...**.
3. Open the **Documents** folder.
4. Select the `technical-writing-portfolio` folder.
5. Select **Open**.
6. Confirm that the repository's files, including `README.md`, appear in the Explorer panel on the left.

## Troubleshooting

This section helps readers resolve common problems they may encounter while following this guide.

### Git Is Not Recognized

1. Repeat the installation steps and wait for the Command Line Developer Tools to finish installing.
2. Run the following command. 

   ```bash
   git --version
   ```

### Repository Not Found

This error usually means the repository URL is incorrect or the reader does not have access.

Return to GitHub and copy the **HTTPS** URL again rather than typing it manually.

### Repository Folder Already Exists

Git cannot clone the repository if a folder with the same name already exists in the selected location.

Open the existing `technical-writing-portfolio` folder or clone the repository into a different location.

## Next Steps

Git is now installed and configured, and the repository is available on both GitHub and the reader's Mac. Next steps include:

- Edit the `README.md` file to describe the portfolio.
- Add technical writing samples to the repository.
- Learn how to use `git add`, `git commit`, and `git push` to upload changes to GitHub.
- Continue updating the portfolio as new projects are completed.


