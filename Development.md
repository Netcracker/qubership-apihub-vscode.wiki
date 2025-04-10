# Description
This documentation describes the features and difficulties faced by developers while creating `qubership-apihub-vscode`.

# Base
## Notifications
### Lines
Line breaks are not supported.

### Links
You can add URL links or commands link.
`[{link_name}](command:{command_name})`

**Example:**
`Configuration file is not valid. Please read the [manual](command:apihubExtension.show.readme)`

## README
### Images
Relative paths in markdown will be replaced with absolute paths from github during packaging in a vsix file.
To do this, use the `package.json` "repository" section must be specified.

**Example:**

Readme in develop branch: `<img src="/docs/img/qubership-apihub-extension.png">`

Readme in vsix file: `<img src="https://github.com/Netcracker/qubership-apihub-vscode/raw/develop/docs/img/qubership-apihub-extension.png">`


# Tree
![image](https://github.com/user-attachments/assets/869a8020-af27-4ee5-9663-250b352fdbb4)

_Tree example_

See more: [TreeDataProvider API](https://vscode-api.js.org/interfaces/vscode.TreeDataProvider.html)

## Checkbox
In order for the checkboxes to be displayed in the tree, you need to fill in the [CheckBoxState](https://vscode-api.js.org/classes/vscode.TreeItem.html#checkboxState) in the [TreeItem](https://vscode-api.js.org/classes/vscode.TreeItem.html).


# Webview
Displays html content, similarly to an iframe.

See more: [Webview API](https://vscode-api.js.org/interfaces/vscode.Webview.html)
## View
A webview based view.

![image](https://github.com/user-attachments/assets/47ca8133-5f25-41ec-ac9a-17300362a839)

_WebviewView example: Publish section_

### Collapsed
You are limited to working with the view in your Webview. One of these limitations is the inability to fully interact with the view. You can expand it (show), but you won't be able to call collapsed.

**Tip:** Use [show](https://vscode-api.js.org/interfaces/vscode.WebviewView.html#show) for expand

# VSCode Elements
### Chips
