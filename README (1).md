# Getting Started with TypeScript

## 1. Introduction to TypeScript

### What is TypeScript?

-   TypeScript is a **superset of JavaScript** --- it adds extra
    features to JavaScript.
-   It compiles (converts) into regular JavaScript, so it runs anywhere
    JavaScript does.
-   TypeScript files use the `.ts` extension instead of `.js`.

### How TypeScript Works

1.  You write code in TypeScript (`.ts` files).
2.  The TypeScript compiler converts it into JavaScript (`.js` files).
3.  The generated JavaScript runs in browsers, Node.js, or any
    JavaScript environment.

### TypeScript vs. JavaScript

-   All JavaScript code is valid TypeScript.
-   If your JavaScript code works, it will work in TypeScript too.
-   TypeScript adds optional features, such as types, to make coding
    safer and easier.

## 2. Why Use TypeScript?

-   Helps catch mistakes early, before running the code.
-   Makes large projects easier to manage.
-   Works smoothly with existing JavaScript code.

## 3. Setting Up TypeScript

To begin with TypeScript, you need the following tools:

-   **Node.js:** Lets you run the TypeScript compiler.
-   **TypeScript Compiler:** Converts TypeScript code into JavaScript.
-   **Visual Studio Code (recommended):** A free code editor that works
    well with TypeScript.

### Step 1: Install Node.js

1.  Visit the [Node.js download page](https://nodejs.org/).
2.  Download and install the appropriate version for your operating
    system. The source material recommends version 18 or later.
3.  Verify the installation in a command line:

``` bash
node -v
# or
node --version
```

You should see a version number, for example `v22.12.0`.

### Step 2: Install the TypeScript Compiler

1.  Open the command line.
2.  Install TypeScript globally:

``` bash
npm install -g typescript
```

3.  Check that TypeScript is installed:

``` bash
tsc -v
# or
tsc --version
```

You should see a version number, for example `Version 5.8.2`.

#### Windows: Fixing a `'tsc' is not recognized` Error

If Windows cannot recognize the `tsc` command:

1.  Open this folder:

``` text
C:\Users\<your-username>\AppData\Roaming\npm
```

2.  Copy the folder path.
3.  Add that path to your System Environment Variables.

### Step 3: Install TSX (to Run TypeScript Directly)

To execute TypeScript files without compiling them first, install `tsx`
globally:

``` bash
npm install -g tsx
```

### Step 4: Install Visual Studio Code

1.  Visit the [Visual Studio Code download
    page](https://code.visualstudio.com/).
2.  Download the version for your operating system (Windows, macOS, or
    Linux).
3.  Run the installer and follow the installation steps.
4.  Open VS Code.

## 4. Quick Summary

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Node.js                             Runs JavaScript and provides the
                                      runtime used in this setup

  TypeScript Compiler (`tsc`)         Converts `.ts` files into `.js`
                                      files

  VS Code                             Recommended editor for writing
                                      TypeScript

  TSX                                 Runs TypeScript files directly
                                      without a separate compile step
  -----------------------------------------------------------------------

You are now ready to start coding in TypeScript.

## 5. First TypeScript Program

### Step 1: Create a Project Folder

Create a new folder, for example:

``` text
TSDemo
```

### Step 2: Open the Folder in VS Code

1.  Open VS Code.
2.  Select **File → Open Folder**.
3.  Select your project folder.

### Step 3: Create a TypeScript File

1.  Create a file named `app.ts` inside the project folder.
2.  Add the following code:

``` typescript
console.log("Welcome to TypeScript!");
```

### Step 4: Open the Terminal in VS Code

-   Press \`Ctrl + \`\` (backtick), or
-   Select **Terminal → New Terminal**.

### Step 5: Compile TypeScript to JavaScript

Run:

``` bash
tsc app.ts
```

This generates `app.js`, the JavaScript version of the TypeScript file.

### Step 6: Run the JavaScript File

Execute the generated JavaScript file using Node.js:

``` bash
node app.js
```

Expected output:

``` text
Welcome to TypeScript!
```

## 6. Run TypeScript Without Compiling

If you installed `tsx`, you can run the `.ts` file directly:

``` bash
tsx app.ts
```

This executes the TypeScript file without requiring you to compile it
into a separate JavaScript file first.

## 7. Troubleshooting: PowerShell Execution Policy Error

When running the TypeScript compiler command on Windows, PowerShell may
display an execution-policy error because script execution is disabled.

### Solution

Run the following command in PowerShell:

``` powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

This changes the execution policy for the current Windows user. Apply it
only if permitted by your organization's device and security policies.

## 8. Learning Resources

-   [Node.js](https://nodejs.org/)
-   [Visual Studio Code](https://code.visualstudio.com/)
-   [TypeScript Official
    Documentation](https://www.typescriptlang.org/docs/)
-   [Pavan Online Trainings](https://www.pavanonlinetrainings.com/)
-   [SDET Pavan YouTube Channel](https://www.youtube.com/@sdetpavan)

------------------------------------------------------------------------

**Happy Learning!**
