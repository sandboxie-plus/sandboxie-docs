# Allow Force System

<div id="allowforcesystem"></div>

`AllowForceSystem` lets the driver consider service identities during normal forcing and alert evaluation. This is a global setting. The settings catalog lists it from 1.16.0.

## Syntax

```ini
AllowForceSystem=y|n
```

By default (`n`), the main force, alert and Mark-of-the-Web checks skip processes running as LocalSystem (`S-1-5-18`), LocalService (`S-1-5-19`) or NetworkService (`S-1-5-20`). A parent identified as DcomLaunch is an explicit exception, not a general exception for all SYSTEM parents.

## Usage

```ini
[GlobalSettings]
AllowForceSystem=y
```

New launches under those identities can now match the configured rules. This does not force all services or change already-running processes. Review broad force and blocking rules before enabling it.

See also: [Program Forcing Controls](ProgramForcingControls.md).
