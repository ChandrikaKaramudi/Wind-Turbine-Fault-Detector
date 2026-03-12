# How to Push Your Project to GitHub

It appears that `git` is currently not recognized in your terminal. This guide will walk you through installing Git and pushing your `Wind-Turbine-Fault-Detector` project to GitHub.

## Step 1: Install Git

1.  Download Git from [git-scm.com](https://git-scm.com/downloads).
2.  Run the installer. You can use the default settings for most options.
    *   **Important**: specific options like "Adjusting your PATH environment" should be set to "Git from the command line and also from 3rd-party software" (usually default) ensures it works in your terminal.
3.  After installation, close your current terminal/VS Code and reopen it to refresh the Path.
4.  Verify installation by running:
    ```powershell
    git --version
    ```
    You should see a version number like `git version 2.x.x`.

## Step 2: Prepare Your Local Repository

Your project already has a `.git` folder and a `.gitignore` file, which is great! The `.gitignore` is '0,.;. correctly examining `*.joblib` files, which are too large for standard GitHub uploads (GitHub has a 100MB limit).

1.  Open your terminal in the project directory: `c:\Users\chand\Downloads\Wind-Turbine-Fault-Detector`
2.  **Check Status**:
    ```powershell
    git status
    ```
    This will show which files are ready to be staged.

3.  **Stage Files**:
    Add all files to the staging area:
    ```powershell
    git add .
    ```

4.  **Commit Files**:
    Save your changes with a message:
    ```powershell
    git commit -m "Initial commit of Wind Turbine Fault Detector"
    ```

## Step 3: Create Repository on GitHub

1.  Log in to [GitHub](https://github.com).
2.  Click the **+** icon in the top-right corner and select **New repository**.
3.  **Repository Name**: Enter `Wind-Turbine-Fault-Detector`.
4.  **Visibility**: Choose Public or Private.
5.  **Initialize this repository with**:
    *   [ ] Add a README file (**Leave Unchecked**)
    *   [ ] Add .gitignore (**Leave Unchecked**)
    *   [ ] Choose a license (**Leave Unchecked**)
    *   *We leave these unchecked because you already have local code to push.*
6.  Click **Create repository**.

## Step 4: Connect and Push

Once the repository is created, GitHub will show you a page with setup commands. Look for the section **"…or push an existing repository from the command line"**.

1.  **Link your local repo to GitHub**:
    Replace `YOUR_USERNAME` with your actual GitHub username in the URL below (or copy the line directly from GitHub):
    ```powershell
    git remote add origin https://github.com/YOUR_USERNAME/Wind-Turbine-Fault-Detector.git
    ```

2.  **Rename branch to main** (standard practice):
    ```powershell
    git branch -M main
    ```

3.  **Push your code**:
    ```powershell
    git push -u origin main
    ```

### Troubleshooting
- **Permission Denied/Login**: You may be asked to sign in. A browser window or a popup should appear. Follow the prompts to authorize.
- **Large Files**: If you get an error about file size (files > 100MB), double-check that `.gitignore` contains `*.joblib`. Your current `.gitignore` does include this, so you should be safe as long as those files weren't forcibly added.
