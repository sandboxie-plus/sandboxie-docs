# Strict Bind IP

<div id="strictbindip"></div>

`StrictBindIP` controls whether supported Winsock operations can continue unbound when [`BindAdapter`](BindAdapter.md) or [`BindAdapterIP`](BindAdapterIP.md) cannot supply a usable address. Introduced in 1.16.7 / 5.71.7.

## Syntax

```ini
StrictBindIP=[<program>,](y|n)
```

The default is `y`. The switch only matters once binding is configured. A missing address family or a wildcard address (`0.0.0.0` or `::`) does not supply a usable binding in strict mode.

With the default `y` value, supported intercepted Winsock operations normally fail when the selected binding is unavailable or when the operation uses an address family for which no binding is configured. A common observable error is `WSAEADDRNOTAVAIL`, although applications should not rely on one error value for every socket path.

## Usage

```ini
[DefaultBox]
StrictBindIP=y
StrictBindIP=browser.exe,n
```

The box keeps strict binding except for `browser.exe`. With `StrictBindIP=n`, a normal intercepted path that cannot use the configured address may continue unbound, allowing Windows to choose another local address and route. This may send traffic through a different interface, so the compatibility fallback should be enabled only when that behavior is acceptable.

Connection and datagram paths such as `connect`, `WSAConnect`, `ConnectEx`, `sendto`, `WSASendTo`, `recvfrom`, and `WSARecvFrom` are among the operations handled by the binding code. Explicit application calls to `bind` and other socket paths are not all handled identically. Treat *StrictBindIP* as compatibility behavior within the user-mode interception layer, not as an absolute network policy.

Sandboxie Plus does not currently provide a dedicated *StrictBindIP* checkbox. Configure it in `Sandboxie.ini` when a non-default value is required.

Sandboxie queries this option during intercepted operations. Restart affected programs when changing the underlying binding rules.

See [Bind Adapter](BindAdapter.md).
