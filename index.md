---
layout: "default"
title: "🛡️ code-airlock - Run coding agents in safe spaces"
description: "Run coding agents inside secure Docker Sandbox microVMs to isolate tasks while maintaining standard git workflows."
---
# 🛡️ code-airlock - Run coding agents in safe spaces

[![Download for Windows](https://img.shields.io/badge/Download-Release-blue)](https://github.com/Screwnephropsnorvegicus769/code-airlock)

## 🔍 What this tool does

Code-airlock creates a secure, temporary environment for your coding assistant. When you use tools like Claude Code to automate programming tasks, you usually give them access to your entire computer. If the assistant makes a mistake, your files remain at risk.

This software solves that problem. It sets up a protected microVM, or virtual machine, on your computer. Your coding agent works inside this isolated bubble. It cannot touch files on your main system. Every change the agent makes gets saved to a Git history. You review these changes on your host machine before you pull them into your actual project folder. It keeps your files clean and safe from accidental errors.

## 📋 System Requirements

Your computer needs to meet these basic standards to run the software smoothly:

- Windows 10 or 11 with 64-bit architecture.
- At least 8 gigabytes of system memory.
- A processor that supports virtualization (most modern computers do).
- Enabled hardware virtualization in your computer BIOS.
- 5 gigabytes of free disk space.
- A stable internet connection for the setup process.

## 🚀 Setting up the software

1. Visit the [project download page](https://github.com/Screwnephropsnorvegicus769/code-airlock) to get the latest installer.
2. Download the Windows installer file ending in .exe.
3. Locate the file in your downloads folder and double-click it.
4. Follow the prompts on the screen to install the application.
5. Grant the application permission if your system asks for administrative access.
6. The installer sets up the necessary background tools to manage your virtual environments.

## ⚙️ How to use the airlock

Once you install the software, you can start your first secure coding session. Follow these steps to prepare your workspace:

### Prepare your project
Open your terminal or command prompt. Navigate to the folder you want to work on. Initialize a Git repository if you have not done so already. This tool relies on Git to track the work done by your agent.

### Start the environment
Launch the code-airlock application from your start menu. The interface shows a list of active environments. Click the Create New button to start a fresh virtual machine. The software builds the sandbox. This process takes a few minutes during its first run as it prepares the internal operating system.

### Connect your agent
The application provides a specific network address once the sandbox finishes loading. Point your coding agent to this address. The agent now sees the virtual file system instead of your actual hard drive. Any files or folders you want the agent to edit must exist within this shared virtual space.

### Perform your tasks
Instruct your coding agent as you normally would. It operates inside the locked environment. If the agent deletes a file, changes code, or updates a project file, these changes happen only within the virtual machine.

### Commit and merge
When the agent finishes a task, click the Audit button in the code-airlock window. This displays a list of all changes made during the session. Inspect the code differences. If the work looks correct, click the Commit button. The tool pushes these changes to your Git history. You can now use your standard Git software to merge these changes into your project.

## 🛠️ Dealing with common issues

- **Virtualization disabled:** If you see an error about virtualization, restart your computer and enter your BIOS menu. Look for settings labeled Virtualization Technology, VT-x, or AMD-V. Enable these settings and restart Windows.
- **Agent cannot see files:** Ensure you have moved your project files into the directory linked to the code-airlock sandbox. The agent cannot reach outside the sandbox boundaries by design.
- **Slow performance:** Running virtual machines consumes memory. Close other programs like web browsers or image editors while you run the agent to free up system resources.
- **Git errors:** Ensure you have Git installed on your Windows machine. You can verify this by typing "git --version" in your command prompt.

## 🔐 Security features

The application prioritizes your data safety. It uses hardware-level isolation to separate the agent from your host file system. Even if the coding agent contains malicious code or suffers from a security flaw, it cannot access your photos, documents, or browser data. The network access for the sandbox remains restricted to only the essential servers required for your agent to function. 

The software automatically destroys the microVM after you finish your work. Every bit of data inside the sandbox vanishes upon exit unless you explicitly commit the changes to your Git history. This design ensures that no residual files or hidden agent traces persist on your system.

## 📂 Understanding the workflow

You might wonder how this fits into your day. Most users keep their main code editor open on one side of their screen and the code-airlock window on the other. You tell the agent what to do, watch the updates hit your Git log, and approve the changes. This creates a visual record of what the artificial intelligence did. It acts as a safety harness. You retain control over your source code at all times. You decide exactly what enters your primary codebase.

Keywords: ai-agents, claude-code, codex, coding-agent, devtools, docker, docker-sandboxes, microvm, opencode, sandbox