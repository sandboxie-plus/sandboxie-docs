# Firefox Tips

## Tips Specific to Firefox

In **Sandboxie Plus**, review [application templates](../PlusContent/SoftwareCompatibility.md) for Firefox. Use [Force Program](ForceProcess.md) if you want new launches to enter a particular sandbox. Check the running process in [SandMan](../PlusContent/SandMan.md) before testing a profile change.

For persistent bookmarks or cookies, review which profile data the selected template shares. A change written directly to the host profile can survive deletion of the sandbox. Back up the profile before changing the rules.

**Sandboxie Classic:** The following screenshot and option names describe the older Sandboxie Control interface. The database examples reflect older Firefox versions, not a checklist for a current profile.

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > [Applications > Web Browser > Firefox](ApplicationsSettings.md#firefox)

![](../Media/WebBrowserSettings2.png)

* * *

**Always Run In Sandbox**

*   Setting: Force Firefox to run in this sandbox

This setting tells Sandboxie to automatically supervise any instance of Firefox as it starts, even if it was not started directly through a Sandboxie facility or command.

* * *

**Updating Firefox and its Add-ons**

Updates stored only in the sandbox are lost when its contents are cleared. Check the installation and profile you are updating; browser files and add-on settings may be stored in different places.

SandMan calls the temporary override [Pause Forcing Programs](ForceDisableSeconds.md). Classic calls it [Disable Forced Programs](FileMenu.md#disable-forced-programs). This affects new launches, not an already running Firefox process.

* * *

**Bookmarks, History and Favorites**

*   Setting: Allow direct access to Firefox bookmarks and history database

With direct access, changes to the shared bookmarks database can persist outside the sandbox. Older Firefox profiles used `places.sqlite` for both bookmarks and browsing history.

If you want to retain bookmarks but not browsing history, first check whether your profile stores them together. Sharing the database can share both.

* * *

**Cookies**

*   Setting: Allow direct access to Firefox cookies

Sharing the cookie database lets changes persist in the host profile. If cookies are stored only in the sandbox, clearing its contents also removes those sandboxed changes. Check the profile rules before relying on either behavior.

* * *

**Phishing Database**

*   Setting: Allow direct access to Firefox phishing database

Older versions of Firefox used local phishing database files such as `urlclassifier*.sqlite`. This template was intended to avoid repeatedly copying or downloading that data. The file name and the template default should not be assumed for newer versions.

* * *

**Full Profile Access**

*   Setting: Allow direct access to entire Firefox profile folder

Sharing the entire profile gives the sandboxed browser access to more than bookmarks or cookies. If you only want one type of data to persist, check whether a narrower template is available.

* * *

## General Tips

For Sandboxie Plus, see [General Tips](GeneralTips.md) for automatic cleanup and visual indicators. The screenshots below show Sandboxie Control (Classic).

**Automatic Delete Sandbox**

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > [Delete](DeleteSettings.md) > [Invocation](DeleteSettings.md#invocation)

![](../Media/DeleteInvocationSettings.png)

*   Setting: Automatically delete contents of sandbox

This option requests automatic deletion of the sandbox contents after its programs stop. It is not the same as removing the sandbox definition.

* * *

**Highlight Windows of Programs Running Under Sandboxie**

[Sandboxie Control](SandboxieControl.md) > [Sandbox Settings](SandboxSettings.md) > [Appearance Settings](AppearanceSettings.md)

![](../Media/AppearanceSettings.png)

*   Setting: Display a border around the window

This setting tells Sandboxie to draw a color border around windows that belong to programs running in this sandbox. The default color is yellow, but you can select a different color for every sandbox.

Alternatively, if you wish to blur the distinction between programs running under the supervision of Sandboxie and those that are not, select the setting "Don't show Sandboxie indicator in the window title."
