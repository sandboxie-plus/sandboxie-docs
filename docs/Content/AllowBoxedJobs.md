# Allow Boxed Jobs

<div id="allowboxedjobs"></div>

`AllowBoxedJobs` permits real nested application Jobs while retaining Sandboxie's root Job Object. It was introduced in 0.8.5 / 5.50.5.

## Syntax

```ini
AllowBoxedJobs=y|n
```

The default is `n`. Windows 8, Windows Server 2012 or later is required for nested Jobs. This is a box-wide switch, not an exception for a single program.

## Usage

```ini
[DefaultBox]
AllowBoxedJobs=y
```

Restart affected programs to apply the setting. Unlike [NoAddProcessToJob](NoAddProcessToJob.md), it retains the root Job and its resource limits.

With `AllowBoxedJobs=n`:

- named Job Objects used by sandboxed applications are still handled inside Sandboxie's object-namespace model;
- Sandboxie prevents real assign and terminate control over boxed Job Objects;
- assignment requests can be compatibility-simulated instead of creating a real nested assignment;
- related compatibility handling is used for Job completion-port and process-creation Job-list operations.

With `AllowBoxedJobs=y` on a supported Windows version:

- real nested Job assignment is allowed;
- assign and terminate access can be granted for boxed Jobs where permitted by the sandbox object rules;
- Sandboxie's root Job remains present;
- the root Job's configured resource limits remain active;
- Sandboxie's object-namespace isolation continues to apply.

While Sandboxie's root Job is in use, `AllowBoxedJobs=y` does not allow application-owned nested Jobs to add or replace Job Object UI restrictions. Requests by sandboxed applications to set `JobObjectBasicUIRestrictions` are ignored for compatibility and report success, while any UI restrictions already applied by Sandboxie's root Job remain unchanged.

Sandboxie enforces these decisions through both its user-mode API handling and driver-level Job Object access checks.

## Version history

- **Changed in 1.1.1 / 5.56.1:** The default changed to `y`.
- **Changed in 1.1.3 / 5.56.3:** Compatibility problems led to restoring `n`.

See also: [Job Objects](JobObjects.md).
