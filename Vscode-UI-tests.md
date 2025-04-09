# Description
This page describes how to work with tests and test features.

# Running
## Run
The tests are started by running the `test:ui` script.
## Debug
### Local
Local tests fully support Breakpoints. The following is a description of the startup instructions.

![image](https://github.com/user-attachments/assets/ccbcb8ea-b00b-4dbf-814d-05abaef798ea)

To run local tests in debug mode, follow these steps:
1. Go to the `Run and Debug` section
1. Select `Debug UI Tests`
1. Run the tests. In the future, you can run the tests by pressing F5.

Before the tests, do not forget to turn on the local server `dev:backend`. This is necessary for Environment and Publish tests.

You can also modify launch.json and add a preLaunchTask with the launch of the local server for "Debug UI Tests".

### Remotely
To simple debug on Github Actions, use base64 screenshots.

Example: `VSBrowser.instance.driver.takeScreenshot()`

# Platforms
Tests for different platforms can be performed in different ways. This applies to platform features and execution speed. 
### Mac OS
We noticed that the speed of the tests on Mac OS was higher than on other platforms. We've been catching random crashes of tests and the instability of tests in general. 

Adding delays simulating user actions fixed the crashes of the tests.

Example: `new Promise((res) => setTimeout(res, 1000));`
### SecretStorage
The implementation of the secret storage will be different on each platform.
### Path
You must use `path` to work with paths. The platform-specific file separator. `\\` or `/`.

# Workspace
UI Testing Framework "vscode-extension-tester" allows you to work with multiple resources simultaneously using Workspace.

Example: `VSBrowser.instance.openResources(resource_path_1, resource_path_2)`

**Attention:**

![image](https://github.com/user-attachments/assets/e29e81af-cae5-4c78-9cbb-94834d867f37)

Closing or leaving a Workspace causes a modal window, which may interfere with the tests. You need to close the window to continue the tests. The "vscode-extension-tester" framework allows you to work with modal windows and we can simulate clicking in a modal window to close it.

# Webview
Description of working with webview elements.
## Navigate
### Switch
To get data and fields from the webview, you need to fall inside the iframe. The `switchToFrame` is used for this. To access the external variables again, return from the iframe using the `switchBack`.

Use: `switchToFrame` and `switchBack`.

**Attention:**
When working with webview, do not forget to use `switchBack`, otherwise further tests will not be able to access the resources. 

**Tip**: Place the `switchBack` in the `after` section

### Multiple webviews
At the time of writing the tests, we could not select the desired webview if there are several of them on the screen. To overcome this limitation, we collapsed the webviews we didn't need and got access to the one we needed.

Use: `ViewSection.collapse`

# Environment
These tests will run inside a special instance of VS Code named the Extension Development Host. There is one host for all tests.
## Clearing
After each test, the workspace must be cleared.

**Tip**: Use the `after` section to clean up the environment after the tests and the `before` section to create the right environment for the tests.

### Fields
Since we use `vscode-elements`, `WebElement.clear` does not work for us. We use a method of clearing fields, namely simulating keyboard usage.
Example: `WebElement.sendKeys(Key.END);`
`WebElement.sendKeys(Key.SHIFT + Key.HOME);`
`WebElement.sendKeys(Key.BACK_SPACE);`