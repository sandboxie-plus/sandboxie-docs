# Getting Started with Sandboxie Plus

Run a text editor in a new sandbox, save a test file, then bring the file out of the sandbox. At the end you will have a document you can open normally and an empty sandbox you can reuse.

Open **Sandboxie Plus**. If the [Setup Wizard](setup-wizard.md) appears, finish it first. The main window is called [SandMan](SandMan.md). If you use the separate Sandboxie Control application, follow the [Classic tutorial](../Content/GettingStarted.md) instead.

## Create a test sandbox

1. Choose **Sandbox > Create New Box**. In Vintage View, choose **Sandbox > Create New Sandbox**.
2. Enter a name such as `FirstTest`. Use a new name rather than a sandbox that already contains files.
3. Select **Standard Sandbox** and check **Configure advanced options**.
4. On **Sandbox location and behavior**, make sure **Auto delete content when last process terminates** is unchecked. This keeps the test file available for manual recovery after you close the editor.
5. Continue through the wizard and choose **Finish**. Find your new sandbox in the main window.

You can [compare the sandbox presets](box-preset-comparison.md) later. This exercise uses the standard preset without custom access rules.

## Run a text editor

1. Right-click **FirstTest** and select **Run > Run Program**. In Vintage View, select **Run > Run Any Program**.
2. Enter `notepad.exe` or browse to a desktop text editor you already use. Confirm the dialog.
3. Expand **FirstTest** in SandMan. Check that the editor process appears beneath it **before saving anything**.

If the editor reused a window that was already open outside the sandbox, close that window after saving any work and try again. If the editor still does not appear under **FirstTest**, try another desktop editor. A familiar-looking window alone does not tell you which sandbox is running it.

## Save a file inside the sandbox

Type a short line of text. Use **Save As** and save the document in **Documents** with a name that does not already exist, such as `FirstTest-note.txt`. Close the editor normally.

The editor sees your Documents folder, but with these settings the new file normally goes into sandbox storage. If [Immediate Recovery](../Content/ImmediateRecovery.md) offers to recover the file, you can do so now. If you already recovered it, skip the manual recovery steps below.

## Recover the document

1. Right-click **FirstTest** and choose **Recover Files**. In Vintage View, choose **Quick Recover**.
2. Select your test document. If it is missing, choose **Refresh**, then try **Show All Files**. See [File Recovery](FileRecovery.md) for the folder and exclusion settings.
3. Set **Recover target** to **Original location** and click **Recover**. If a file with that name already exists, cancel the overwrite and use **Browse for location** to choose another folder.

Open the destination in Windows File Explorer **outside the sandbox**. Open the recovered file and check that it contains the text you typed. Recovery moves the file out of the sandbox, so it may no longer appear in the recovery list.

## Empty the test sandbox

Only continue after you have verified the recovered document and checked that nothing else in **FirstTest** needs saving. Close any remaining programs in that sandbox.

Right-click **FirstTest**, choose **Delete Content** and check the sandbox name before confirming. This clears the test sandbox's contents but keeps its configuration. The recovered document should still be available outside the sandbox. **Remove Sandbox** is a separate command for removing the sandbox definition.

Next, explore the [SandMan main window](SandMan.md) or learn how [shell integration](ShellIntegration.md) lets you start programs from Windows Explorer.
