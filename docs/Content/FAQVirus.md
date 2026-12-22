# FAQ Virus

Sandboxie separates many changes made by a program from the rest of the computer. It does not identify malware or tell you whether a file is trustworthy.

If you received an alert, first note the file path and the time. A detection in sandbox storage, a recovered file and a detection elsewhere on the host call for different checks.

### Q. What does malicious software do?

A. Malicious software may change files, read information or communicate over the network. Not all of these actions leave a file you can remove afterward.

### Q. How does Sandboxie protect against computer viruses?

A. Sandboxie can redirect file and registry changes into sandbox storage. The result depends on the [sandbox preset](../PlusContent/box-preset-comparison.md) and [access rules](ResourceAccess.md). A program with direct access to a host folder can change files there.

### Q. Does Sandboxie remove viruses?

A. No. **Delete Content** clears sandbox contents, including legitimate files you have not recovered. It does not disinfect the host, recall sent data or undo changes to files outside the sandbox.

### Q. Is Sandboxie an anti-virus?

A. No. Antivirus software looks for threats. Sandboxie restricts what programs can do and where their changes are stored.

### Q. Should I use Sandboxie instead of anti-virus software?

A. No. Isolation and malware detection serve different purposes. Running a file in a sandbox does not certify it as safe to recover or open elsewhere.

### Q. Is Sandboxie 100% fool-proof?

A. No. A sandbox is not a guarantee against every threat. Consider what the program can read, write or send, not just where it saves new files.

### Q. Can the anti-virus detect a virus in the sandbox?

A. An antivirus product can report a file in sandbox storage. The storage location is configurable, so compare the reported path with the [sandbox storage location](../PlusContent/SandboxStorageLocations.md) rather than assuming a particular drive.

### Q. How should I respond to the anti-virus detecting a virus

A. Follow the security product’s instructions. Do not open or recover the flagged item to inspect it. If a file has already been recovered, check the destination as well. Deleting the sandbox does not delete that external copy.

### Q. When the anti-virus moves a virus file out of the sandbox and into quarantine, does it bypass Sandboxie?

A. A host antivirus product can act on a stored file independently of the sandboxed program. A quarantine action alone does not show that the program ran outside its sandbox.

### Q. Will viruses remain in the sandbox after I close all programs in the sandbox?

A. Closing a program does not normally remove its files. [Auto Delete](AutoDelete.md) can clear contents after the sandbox closes. Otherwise, in SandMan, check the selected sandbox and choose **Delete Content** when you no longer need its files. **Remove Sandbox** also removes the sandbox definition. See [Sandbox Management](../PlusContent/SandboxManagement.md).

### Q. Do I have to securely wipe the contents of the sandbox to make sure the virus is gone?

A. [Secure deletion](SecureDeleteSandbox.md) concerns whether deleted data can be recovered from storage. It is not a malware scan or a way to reverse changes outside the sandbox.

### Q. Why does my anti-virus detect a virus in the _System Volume Information_ folder?

A. A detection in this Windows-managed location is not the same as a detection in the active sandbox. Check the full path and the security product’s report. Do not assume that clearing a sandbox will remove the reported item.

### Q. My computer is already infected with a virus, will Sandboxie protect against that virus?

A. No. Starting another application in a sandbox does not contain a program already running on the host or repair existing damage.

### Q. Does Sandboxie protect against the KillDisk virus?

A. Do not rely on a sandbox as a guarantee against a particular malware family. The name of a threat alone does not establish what happened on your computer.

### Q. Can I install an anti-virus (or firewalls or other security software) into the sandbox?

A. A product that needs a system service or driver may not work in a sandbox. Installing a scanner inside a sandbox is not a substitute for protection on the host.
