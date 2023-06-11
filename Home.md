# Welcome to the Irvy Wiki

Hello, and welcome to the official Wiki for Irvy, your friendly assistant for setting up automated testing environments. 

## What is Irvy?

Irvy is a powerful command-line tool designed to help both new and seasoned automation engineers setup their test automation projects swiftly and effortlessly. It supports multiple languages, meaning you can transition from one programming language to another with a comparable building block, further boosting your productivity.

Whether you're working in Java and moving to C# or Javascript, Irvy's got you covered! It constructs the folder structure, explains the framework and setup, such as xUnit for C#, pytest for Python, and Jest for Javascript. Simply put, Irvy turns setting up your test automation project from a chore to a breeze.

# Getting Started with Irvy

Welcome to the 'Getting Started' guide for Irvy! This page will walk you through the steps needed to get Irvy up and running on your machine. 

## Prerequisites

Before you can start using Irvy, make sure that you have the following:

- A computer with a supported operating system (Windows, MacOS, Linux).
- Access to a command line terminal.
- Python installed (version 3.7 or later). 

## Installing Python

Irvy runs on Python, so you will need to have Python installed on your computer. 

### Windows

1. Download the latest Python release from the [official website](https://www.python.org/downloads/windows/).
2. Run the installer and make sure to check the box that says 'Add Python to PATH' during the installation process. 

### MacOS

1. MacOS usually comes with Python pre-installed. However, it's usually an older version. We recommend using Homebrew to install the latest version. If you don't already have Homebrew installed, you can install it by running the following command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

2. After installing Homebrew, install Python using the following command:

```bash
brew install python
```

### Linux (Ubuntu)

1. Update your system with the following commands:

```bash
sudo apt update
sudo apt upgrade
```

2. Install Python using this command:

```bash
sudo apt install python3
```

## Installing Irvy

Now that you have Python installed, you can install Irvy directly from PyPI using pip:

```bash
pip install irvy
```

## Verifying Installation

To confirm that Irvy has been installed correctly, run the following command in your terminal:

```bash
irvy
```

If the installation was successful, this command should display the version of Irvy that is currently installed on your machine.

# Using Irvy

Once you've successfully installed Irvy, you're ready to start using it to simplify your test automation setup. This guide will walk you through the basic usage of Irvy.

## How to Use Irvy

Irvy provides a simple command-line interface that guides you through the process of setting up a new test automation project. Here's a step-by-step guide:

1. Open your terminal or command prompt.

2. Type `irvy` and hit Enter.

   This command initiates Irvy and it begins an interactive setup process.

3. Follow the prompts provided by Irvy.

   You'll be asked to select the programming language for your project. Irvy supports multiple languages including Java, C#, and JavaScript.

4. Choose the test framework.

   Based on the chosen language, Irvy presents you with a selection of compatible test frameworks.

5. Specify the directory for your new project.

   Irvy will then ask you where you want to create your new project.

6. Sit back and relax.

   Once you've made your selections, Irvy will create a new test automation project with a basic structure and all the necessary dependencies.

## Example Usage

Here's an example of what using Irvy might look like:

```
$ irvy

Welcome to Irvy!
Let's set up a new test automation project.

Please select a language:
1. csharp
2. python
3. JavaScript
> 1

Please select a test framework:
1. Selenium
2. Playwright
> 1



Now, if you navigate to the new created directory, you'll see a new project set up with the selected test framework created. This project includes a basic example test and all the necessary configuration files.

Remember that Irvy is designed to help you kickstart your test automation projects, but it won't cover every possible scenario. You may need to add additional configurations or dependencies based on the specific needs of your project.


