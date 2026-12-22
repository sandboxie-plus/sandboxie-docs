# Test Email Configuration

This test checks whether one locally saved draft is visible outside the sandbox. It does not establish that every folder, attachment, account or future message will persist.

## Test and Confirm Configuration

Use a separate test profile with no real mail. Back up existing profile data before changing any sharing rules. Do not delete a working sandbox or change its network restrictions for this test.

1. Create a [test sandbox](../PlusContent/GettingStartedPlus.md) with the mail settings you want to check. Keep automatic deletion off so you can inspect the results. Close all running instances of the mail client.
2. In SandMan, right-click the test sandbox and select **Run > Standard Applications > Default eMail Client**. In Vintage View, use **Run > Run eMail Reader**. In [Sandboxie Control](SandboxieControl.md), use **Run Email Reader** from the [Tray Icon Menu](TrayIconMenu.md).
3. Verify that the client is running in the test sandbox and using the test profile. Use an offline, local drafts folder. If the client only offers a synchronized mailbox, this test cannot distinguish a local write from server synchronization.
4. Save a draft with a unique subject. Do not send it. Close the client completely.
5. Open the same test profile outside the sandbox. Confirm that a forcing rule has not put the new instance back in a sandbox. Check the same local drafts folder before reconnecting or synchronizing.

## Interpret the result

- **Draft visible:** The unsandboxed client can read that draft. Check that this is the intended sharing behavior. Direct changes to a shared mail store can survive sandbox cleanup.
- **Draft missing:** Keep the test sandbox. Recheck the selected profile, folder and application template. A draft visible only inside the sandbox can be lost when the sandbox is emptied.
- **Draft appeared after synchronization:** The result does not tell you whether the local mail store is shared.

For Sandboxie Plus, review [Software Compatibility](../PlusContent/SoftwareCompatibility.md). For Classic, see [Applications > Email Reader](ApplicationsSettings.md#email-reader). See also [Email Protection](EmailProtection.md) and [FAQ Email](FAQEmail.md).
