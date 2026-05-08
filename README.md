# 100Hires Portfolio Project Setup

## Tools Installed
* Cursor IDE
* Claude Code Extension (Anthropic)
* Codex Extension (OpenAI)

## Steps Completed
1. Installed Cursor IDE and bypassed Windows Defender security warnings.
2. Navigated the IDE's UI to force the standard Extensions Marketplace to appear.
3. Installed and authenticated the Claude Code and Codex extensions.
4. Created a public GitHub repository.
5. Cloned the repository locally into Cursor.
6. Authored this README to document my troubleshooting process.
7. Committed and pushed the changes to the remote repository.

## Issues Encountered & How I Solved Them
* **Issue 1:** When attempting to log into Cursor, I received a `policy_denied` error blocking my access. 
  * **Solution:** I recognized this as a network/browser security flag and utilized troubleshooting methods (like incognito mode/network switching) to bypass the block and successfully connect my GitHub account.
* **Issue 2:** The Cursor IDE initially booted into an "Agent/MCP" workspace view, completely hiding the standard VS Code extensions menu. 
  * **Solution:** I used the Command Palette (`Ctrl+Shift+P`) and the `File -> Open Folder` functionality to force the IDE into standard developer mode, which revealed the correct marketplace to find Claude and Codex.
* **Issue 3:** The Claude Code extension did not present a manual login screen upon installation.
  * **Solution:** Instead of getting stuck, I verified its status in the accounts menu and confirmed it had auto-authenticated in the background via my connected IDE session.
* **Issue 4:** The Codex extension required a different login method.
  * **Solution:** I located the device authentication prompt, copied the unique device token, and securely authorized the extension via the external OpenAI browser portal.