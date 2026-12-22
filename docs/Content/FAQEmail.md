# FAQ Email

Questions and answers regarding the use of Sandboxie with email software. For a longer discussion, see [Email Protection](EmailProtection.md).

### Q. Why should I use Sandboxie to run my email software?

A. A mail reader processes attachments and other content from outside your computer. A sandbox can separate its local changes from other applications. Decide first which messages and settings must persist when you empty the sandbox.

### Q. Will Sandboxie identify and delete viruses in my email?

A. No. Sandboxie does not scan your inbox or remove individual threats. See [FAQ Virus](FAQVirus.md) for the difference between isolation and detection.

### Q. Message SBIE2212 appears when I run my email software in Sandboxie, does this indicate an error?

A. [SBIE2212](SBIE2212.md) indicates that Sandboxie did not find the expected support for the mail reader. It does not establish that your mail server or password is wrong.

### Q. How do I configure Sandboxie for use with my email software?

A. In Sandboxie Plus, review [application compatibility templates](../PlusContent/SoftwareCompatibility.md) for your client. Check whether the template applies to the profile you actually use. In Classic, see [Applications > Email Reader](ApplicationsSettings.md#email-reader) and [Folders](ApplicationsSettings.md#folders). Before relying on either setup, [test the configuration](TestEmailConfiguration.md) with a separate profile.

### Q. How do I run my email software under Sandboxie?

A. In SandMan, right-click the sandbox and choose **Run > Standard Applications > Default eMail Client**. In Vintage View, choose **Run > Run eMail Reader**. If Windows cannot find the [default mail client](SBIE3209.md), select the executable using **Run > Run Program** (**Run > Run Any Program** in Vintage View). Verify that the process appears under the intended sandbox.

In [Sandboxie Control](SandboxieControl.md), use **Run Email Reader** from the [Sandbox Menu](SandboxMenu.md) or [Tray Icon Menu](TrayIconMenu.md).

### Q. How can I force my email software to always run under Sandboxie?

A. In Sandboxie Plus, use [Force Program](ForceProcess.md) for the mail executable. Verify the rule with a fresh launch after closing existing instances. In Classic, see [Sandbox Settings > Program Start > Forced Programs](ProgramStartSettings.md#forced-programs).

### Q. My email software is periodically updated (automatically or manually). Will the updates become permanent?

A. Updates stored only in the sandbox disappear when you clear its contents. Updates to a shared profile or an installation outside the sandbox are different. Check which copy you are updating before relying on an update.

### Q. Should I create a separate, dedicated sandbox just for email, or can I use the same sandbox for email and web browsing?

A. A dedicated sandbox lets you keep or clear the mail client’s data independently of the browser. If you use the same sandbox for both, review the shared access rules and automatic deletion settings.

### Q. I want to launch my web browser in a sandbox, but not my email software. When I click an email link (_mailto_), the web browser tries to launch my email software in the sandbox. What should I do?

A. Copy the address and paste it into a new message in the mail client you intended to use. This also avoids relying on which instance handles a `mailto:` link.

### Q. I want to launch my email software in a different sandbox than my web browser. When I click an email link (_mailto_), the web browser tries to open my email software in the wrong sandbox. What should I do?

A. Start the mail reader in the intended sandbox, verify the process in SandMan, then paste the address into a new message there.

### Q. I have a web mail account and I read my email via my web browser, do I need to configure anything?

A. Webmail uses the browser rather than a separate desktop mail client. Server-side messages, browser cookies and downloaded attachments are different kinds of data. Use [File Recovery](../PlusContent/FileRecovery.md) for attachments you want to keep outside the sandbox.
