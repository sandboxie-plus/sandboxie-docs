# Frequently Asked Questions

### Overview

*   [What is Sandboxie and how is it different than other solutions?](#what-is-sandboxie-and-how-is-it-different-than-other-solutions)
*   [How safe would I be, by using Sandboxie?](#how-safe-would-i-be-by-using-sandboxie)
*   [Do I need other solutions if I use Sandboxie?](#do-i-need-other-solutions-if-i-use-sandboxie)
*   [What kinds of programs can I run using Sandboxie?](#what-kinds-of-programs-can-i-run-using-sandboxie)
*   [What are the technical requirements to run Sandboxie?](#what-are-the-requirements-to-run-sandboxie)

### Technical

*   [How does Sandboxie protect me, technically?](#how-does-sandboxie-protect-me-technically)
*   [Will Sandboxie protect me from malicious key-loggers?](#will-sandboxie-protect-me-from-malicious-key-loggers)
*   [Some competing products require a reboot to initiate sandboxing, why?](#some-competing-products-require-a-reboot-to-initiate-sandboxing-why)
*   [Why am I getting some Messages from Sandbox Driver?](#why-am-i-getting-some-messages-from-sandbox-driver)
*   [Why are so many files copied into the sandbox?](#why-are-so-many-files-copied-into-the-sandbox)
*   [What are SandboxieRpcSs and SandboxieDcomLaunch?](#what-are-sandboxierpcss-and-sandboxiedcomlaunch)
*   [How can I use Sandboxie to protect myself from viruses in email?](#how-can-i-use-sandboxie-to-protect-myself-from-viruses-in-email)
*   [How to configure Sandboxie for only an occasional use?](#how-to-configure-sandboxie-for-only-an-occasional-use)

### Problems

*   [How do I make Quick Recovery show my saved favorites and downloads?](#how-do-i-make-quick-recovery-show-my-saved-favorites-and-downloads)
*   [I saved a downloaded file, a document or an email inside the sandbox, how do I get it out?](#i-saved-a-downloaded-file-a-document-or-an-email-inside-the-sandbox-how-do-i-get-it-out)
*   [Why does the wrong program start when I run my default Web browser sandboxed?](#why-does-the-wrong-program-start-when-i-run-my-default-web-browser-sandboxed)
*   [Why does Sysinternals Process Monitor not work inside the sandbox?](#why-does-sysinternals-process-monitor-not-work-inside-the-sandbox)
*   If you have a program that doesn't work properly sandboxed, please look it up on the [Known Conflicts](KnownConflicts.md) page before posting a [problem report](https://github.com/sandboxie-plus/Sandboxie/issues/new/choose).

* * *

Back to [HelpTopics](HelpTopics.md)

* * *

### What is Sandboxie and how is it different than other solutions?

Think of your PC as a piece of paper. Every program you run writes on the paper. When you run your browser, it writes on the paper about every site you visited. And any malware you come across will usually try to write itself into the paper.

Traditional privacy and anti-malware software try to locate and erase any writings they think you wouldn't want on the paper. Most of the times they get it right. But first the makers of these solutions must teach the solution what to look for on the paper, and also how to erase it safely.

Think of redirected writes as marks on a transparent sheet laid over the paper. Clearing sandbox contents removes the sheet. It does not erase marks made directly on the paper, such as a file saved through a direct-access rule.

![](../Media/PaperAnimation.gif)

Thanks to _esalkin_ for the paper metaphor. Thanks to _warwagon_ for the graphics.

**Back to [Table of Contents](#overview)**

* * *

### How safe would I be, by using Sandboxie?

Sandboxie can separate changes made by an application from your host files. The result depends on the rules you choose. For example, an application with direct write access to a host folder can change the files there.

Deleting sandbox contents does not undo changes made outside the sandbox or recall information already sent over a network.

See [FAQ Virus](FAQVirus.md) for how to interpret an alert and what cleanup can and cannot do.

**Back to [Table of Contents](#overview)**

* * *

### Do I need other solutions if I use Sandboxie?

Sandboxing and malware detection serve different purposes. An application can appear to work normally inside a sandbox without being safe to run outside it. See [FAQ Virus](FAQVirus.md).

**Back to [Table of Contents](#overview)**

* * *

### What kinds of programs can I run using Sandboxie?

You should be able to run most applications sandboxed.

*   Major Web browsers
*   Mail and news readers
*   instant messengers and chat clients
*   peer-to-peer networking
*   Office Suites (MS Office, LibreOffice, OpenOffice)
*   Most games
    *   in particular, online games which download extension software code

In all cases on this list, your client-side program is exposed to remote software code, which could use the program as a channel to infiltrate your system. By running the program sandboxed, you greatly increase the control you have over that channel.

And in addition, you can even _install_ some applications into the sandbox.

**Back to [Table of Contents](#overview)**

* * *

### What are the requirements to run Sandboxie?

Check the [release notes and downloads](https://github.com/sandboxie-plus/Sandboxie/releases) for the Windows version and architecture supported by the build you intend to install. The lists below include older releases and are not a compatibility guarantee for a current build.

Windows versions covered by earlier and current releases:

*   Windows XP SP3 (Up until Sandboxie 5.22 and solely in [v5.40](https://github.com/sandboxie-plus/Sandboxie/releases/tag/v5.40))
*   Windows Vista SP2 (Up until Sandboxie 5.22)
*   Windows 7 32/64
*   Windows 8.1 32/64
*   Windows 10 32/64 ([Modern Apps not supported](https://github.com/sandboxie-plus/Sandboxie/issues/19))
*   Windows 11 64 ([Modern Apps not supported](https://github.com/sandboxie-plus/Sandboxie/issues/19))

Examples of browsers used with different releases:

*   Internet Explorer 8, 9, 10 & 11
*   Microsoft Edge (Chromium)
*   Google Chrome
*   Firefox
*   Opera
*   PaleMoon
*   SeaMonkey
*   Vivaldi
*   Waterfox
*   Brave Browser
*   And many others!

Sandboxie does not work on...

*   Windows XP x64 bit
*   Windows 95, 98 or ME
*   Mac or Linux operating systems.

Sandboxie should not be installed on Microsoft Server Operating Systems as it's not directly supported. However, we have many users that have deployed it successfully.

You can run Sandboxie in a VM Environment (VMWare, VirtualBox, Apple BootCamp, etc.)

There are no particular hardware requirements to run Sandboxie. However, we do no test on touchscreen devices (many users have successfully installed Sandboxie on Surface pro and similar devices).

Resource use depends on the programs running in the sandbox and the files they create or modify.

**Back to [Table of Contents](#overview)**

* * *

### How does Sandboxie protect me, technically?

Sandboxie applies rules to operations that applications request from Windows. Depending on the resource and rule, Sandboxie can redirect a change into the sandbox, allow access to the original resource or deny the request.

The following classes of system objects are supervised by Sandboxie: Files, Disk Devices, Registry Keys, Process and Thread objects, Driver objects, and objects used for Inter-process communication: Named Pipes and Mailbox Objects, Events, Mutexes (Mutants in NT speak), Semaphores, Sections and LPC Ports. For some more information on this, see [Sandbox Hierarchy](SandboxHierarchy.md).

Sandboxie also takes measures to prevent programs executing inside the sandbox from hijacking non-sandboxed programs and using them as a vehicle to operate outside the sandbox. For the same reason, Sandboxie doesn't allow a sandboxed process from reading the memory of unsandboxed processes and it provides a feature to hide selected host processes from sandboxed processes. For more information about this, see [#59](https://github.com/sandboxie-plus/Sandboxie/issues/59#issuecomment-653756014) and [0.3 / 5.42 notes](https://github.com/sandboxie-plus/Sandboxie/blob/master/CHANGELOG.md#added-35).

A program that needs to install a driver or integrate with a system service may not work normally in a sandbox.

Separating writes does not necessarily prevent reads. Review [file access](ClosedFilePath.md), [registry access](ClosedKeyPath.md) and [network restrictions](../PlusContent/ProcessRestrictions.md) separately.

**Back to [Table of Contents](#technical)**

* * *

### Will Sandboxie protect me from malicious key-loggers?

Do not assume that typing in a sandboxed window makes the input private. Sandboxie cannot contain a keylogger that is already running outside the sandbox.

It is very difficult to reliably detect a key-logger. For a lengthy explanation, see [Detecting Key Loggers](DetectingKeyLoggers.md). So the most important tool Sandboxie offers you for protection against key-loggers, is to delete the sandbox.

Clearing a sandbox cannot undo the disclosure of information that has already been captured or sent.

**Back to [Table of Contents](#technical)**

* * *

### Some competing products require a reboot to initiate sandboxing, why?

Changes to the computing environment must eventually make their way to disk storage, if they are to be permanent. This obviously applies to files. But it also applies to things like settings and preferences saved in the system registry.

Some competing products require a reboot before each use, because they sandbox disk storage as a whole. They provide the operating system and everything in it with a single virtual disk, which is used to trap those permanent changes.

The operating system is not designed to use one disk for some tasks, and another disk for other tasks. Therefore a reboot is required to switch to and from the virtual disk.

Sandboxie does not require a reboot because it sandboxes access to files, rather than to the disk as a whole. It also sandboxes access to registry keys. It also sandboxes access to many other classes of system components, in order to trick the sandboxed program into believing that it isn't being tricked.

This low-level sandboxing in some competing products makes it possible to install a wider range of applications and system tools -- including system drivers -- into the sandbox. Sandboxie can install most applications into the sandbox, but not system software nor drivers.

It becomes apparent that, like most other things, each tool has its advantages and disadvantages, and one must choose the best tool for the task at hand.

**Back to [Table of Contents](#technical)**

* * *

### Why am I getting some Messages from Sandbox Driver?

Not every message is an error. In SandMan, switch to **View > Advanced View** and check **Sbie Messages**. Record the full message number and details, then look it up in [SBIE Messages](SBIEMessages.md). See also [Popup Message Log](PopupMessageLog.md) and [Log Messages To A File](MessagesFromSandboxie.md#log-messages-to-a-file).

**Back to [Table of Contents](#technical)**

* * *

### Why are so many files copied into the sandbox?

When a program accesses a file, it declares what operations it plans to do on the file: if it plans to read from the file, to write the file, to change its attributes, and so on. Whenever a program declares any kind of write access to a file, Sandboxie copies it into the sandbox. In some cases, programs declare they intend to write to the file when in fact they do not, but nevertheless Sandboxie must copy the file into the sandbox.

**Back to [Table of Contents](#technical)**

* * *

### What are SandboxieRpcSs and SandboxieDcomLaunch?

See [Service Programs](ServicePrograms.md).

**Back to [Table of Contents](#technical)**

* * *

### How can I use Sandboxie to protect myself from viruses in email?

See [FAQ Email](FAQEmail.md) and [Test Email Configuration](TestEmailConfiguration.md) before using a desktop mail client with a live mailbox.

**Back to [Table of Contents](#technical)**

* * *

### How to configure Sandboxie for only an occasional use?

If you only want to stop the manager from opening when you sign in, change its startup preference:

- **Sandboxie Plus:** Under **Options > Global Settings > Shell Integration > Windows Shell**, clear **Start UI with Windows**. See [Shell Integration](../PlusContent/ShellIntegration.md).
- **Sandboxie Classic:** In [Sandboxie Control](SandboxieControl.md), open **Configure > Windows Shell Integration** and clear **When Windows starts**.

This changes the manager’s startup behavior, not the Windows service startup type. You do not need to change the service just to keep the manager from appearing at sign-in.

**Back to [Table of Contents](#technical)**

* * *

### How do I make Quick Recovery show my saved favorites and downloads?

In SandMan, open **Sandbox Options > File Options > File Recovery** and check the folders listed under **Quick Recovery**. Add the folder where the browser saves downloads. A browser bookmark stored in a profile database is not necessarily a separate file in Favorites. See [Quick Recovery](QuickRecovery.md).

**Back to [Table of Contents](#problems)**

* * *

### I saved a downloaded file, a document or an email inside the sandbox, how do I get it out?

Right-click the sandbox in SandMan, choose **Recover Files** and select the document. Choose **Original location** or **Browse for location**, then **Recover**. Verify the file outside the sandbox before clearing its contents.

If the file is missing, try **Show All Files** and review the [File Recovery](../PlusContent/FileRecovery.md) settings. For mail stored in a mailbox database, see [FAQ Email](FAQEmail.md) rather than assuming an individual message is a standalone file.

**Back to [Table of Contents](#problems)**

* * *

### Why does the wrong program start when I run my default Web browser sandboxed?

Check the default browser for web links in Windows. If launching the browser directly works but the default browser command does not, compare the application chosen for web links with the one chosen for HTML files.

To choose a browser explicitly in SandMan, right-click the sandbox, select **Run > Run Program** (**Run > Run Any Program** in Vintage View) and browse to the browser executable. See also [SBIE3208](SBIE3208.md) for the historical launcher message.

**Back to [Table of Contents](#problems)**

### Why does Sysinternals Process Monitor not work inside the sandbox?

While Process Monitor can't run sandboxed, it can monitor the activity inside the sandbox.

**Back to [Table of Contents](#problems)**
