# Nt Status Codes

Some Sandboxie messages include an eight-digit hexadecimal NTSTATUS code. Look up the code with or without the `0x` prefix. For example, `0xC0000022` and `C0000022` both mean access denied. The accompanying SBIE message identifies the operation that failed.

Read the code in context. A search can finish with `STATUS_NO_MORE_FILES`, and a program can request a larger buffer after `STATUS_BUFFER_TOO_SMALL`. Neither result alone means the sandbox failed. The tables include internal results that Sandboxie checks or returns, even when they do not appear in the message log.

During supporter certificate validation, SandMan interprets `C000000D`, `C0000079` and `C000A000` as an invalid signature. It uses `C0000024` for a certificate intended for a different product and `C0000485` for a certificate tied to a particular machine.

## Success and wait results

| Code | NTSTATUS | Meaning |
| --- | --- | --- |
| `00000000` | `STATUS_SUCCESS` or `STATUS_WAIT_0` | The operation succeeded. For a wait, the first object was signaled. |
| `00000001` | `STATUS_WAIT_1` | The second object in a wait was signaled. |
| `000000C0` | `STATUS_USER_APC` | A user-mode callback interrupted the wait. |
| `00000102` | `STATUS_TIMEOUT` | The wait timed out. |
| `00000103` | `STATUS_PENDING` | The operation will complete asynchronously. |
| `00000105` | `STATUS_MORE_ENTRIES` | More entries are available. |
| `00000106` | `STATUS_NOT_ALL_ASSIGNED` | Some requested privileges or groups were absent from the token. |

## Informational results

| Code | NTSTATUS | Meaning |
| --- | --- | --- |
| `40000000` | `STATUS_OBJECT_NAME_EXISTS` | An object with this name already exists. The caller may have opened it successfully. |
| `4000000E` | `STATUS_IMAGE_MACHINE_TYPE_MISMATCH` | The image was built for a different processor architecture. |
| `40000029` | `STATUS_MP_PROCESSOR_MISMATCH` | The processors are incompatible. Legacy Sandboxie code also returns this when it cannot identify active processors. |

## Warnings

| Code | NTSTATUS | Meaning |
| --- | --- | --- |
| `80000005` | `STATUS_BUFFER_OVERFLOW` | Only part of the result fit in the buffer. |
| `80000006` | `STATUS_NO_MORE_FILES` | The directory search reached the last file. |
| `8000000D` | `STATUS_PARTIAL_COPY` | Only part of the requested memory could be copied. |
| `80000011` | `STATUS_DEVICE_BUSY` | The device is busy. |
| `8000001A` | `STATUS_NO_MORE_ENTRIES` | The enumeration has no more entries. |

## Errors

| Code | NTSTATUS | Meaning |
| --- | --- | --- |
| `C0000001` | `STATUS_UNSUCCESSFUL` | The operation failed without a more specific status. |
| `C0000002` | `STATUS_NOT_IMPLEMENTED` | The requested function has no implementation. |
| `C0000003` | `STATUS_INVALID_INFO_CLASS` | The requested information class is invalid for this operation. |
| `C0000004` | `STATUS_INFO_LENGTH_MISMATCH` | The supplied buffer length does not match the requested information. |
| `C0000005` | `STATUS_ACCESS_VIOLATION` | A program tried to read, write or execute memory it could not access. |
| `C0000008` | `STATUS_INVALID_HANDLE` | The handle is invalid or already closed. |
| `C0000009` | `STATUS_BAD_INITIAL_STACK` | The initial thread stack is invalid. |
| `C000000A` | `STATUS_BAD_INITIAL_PC` | The initial instruction address is invalid. Sandboxie also uses this internally to continue normal processing of a registry request. |
| `C000000B` | `STATUS_INVALID_CID` | The process or thread identifier is invalid. |
| `C000000D` | `STATUS_INVALID_PARAMETER` | A parameter is invalid. |
| `C000000E` | `STATUS_NO_SUCH_DEVICE` | The specified device does not exist. |
| `C000000F` | `STATUS_NO_SUCH_FILE` | The file does not exist. |
| `C0000010` | `STATUS_INVALID_DEVICE_REQUEST` | The device cannot handle this request. |
| `C0000011` | `STATUS_END_OF_FILE` | A read reached the end of the file. |
| `C0000013` | `STATUS_NO_MEDIA_IN_DEVICE` | The drive has no media. |
| `C0000017` | `STATUS_NO_MEMORY` | Windows could not allocate the requested memory. |
| `C000001C` | `STATUS_INVALID_SYSTEM_SERVICE` | The system service number is invalid. |
| `C0000020` | `STATUS_INVALID_FILE_FOR_SECTION` | The file cannot back the requested memory section. |
| `C0000021` | `STATUS_ALREADY_COMMITTED` | The requested memory is already committed. |
| `C0000022` | `STATUS_ACCESS_DENIED` | Access was denied. Check the operation, object path, Windows permissions and applicable sandbox rules. |
| `C0000023` | `STATUS_BUFFER_TOO_SMALL` | The buffer is too small for the requested result. |
| `C0000024` | `STATUS_OBJECT_TYPE_MISMATCH` | The object has the wrong type for this operation. |
| `C000002F` | `STATUS_PORT_MESSAGE_TOO_LONG` | The message exceeds the port's size limit. |
| `C0000033` | `STATUS_OBJECT_NAME_INVALID` | The object name is invalid. |
| `C0000034` | `STATUS_OBJECT_NAME_NOT_FOUND` | The named object was not found. Check the final name in the path. |
| `C0000035` | `STATUS_OBJECT_NAME_COLLISION` | The caller tried to create an object whose name is already in use. |
| `C0000038` | `STATUS_DEVICE_ALREADY_ATTACHED` | A device is already attached at the requested location. |
| `C0000039` | `STATUS_OBJECT_PATH_INVALID` | The object path is invalid. |
| `C000003A` | `STATUS_OBJECT_PATH_NOT_FOUND` | An intermediate part of the path could not be found. |
| `C000003B` | `STATUS_OBJECT_PATH_SYNTAX_BAD` | The path uses invalid syntax. |
| `C0000043` | `STATUS_SHARING_VIOLATION` | The requested access conflicts with how another handle opened the file. |
| `C0000044` | `STATUS_QUOTA_EXCEEDED` | The operation would exceed a quota. |
| `C000004D` | `STATUS_INCOMPATIBLE_FILE_MAP` | The requested file mapping conflicts with an existing mapping. |
| `C0000054` | `STATUS_FILE_LOCK_CONFLICT` | A lock on part of the file prevents the operation. |
| `C0000056` | `STATUS_DELETE_PENDING` | The file is marked for deletion and still has open handles. |
| `C0000058` | `STATUS_UNKNOWN_REVISION` | The revision number is unknown. |
| `C0000059` | `STATUS_REVISION_MISMATCH` | The expected and supplied revisions differ. |
| `C000005A` | `STATUS_INVALID_OWNER` | The specified account cannot be assigned as owner. |
| `C000005B` | `STATUS_INVALID_PRIMARY_GROUP` | The specified group cannot be assigned as the primary group. |
| `C000005C` | `STATUS_NO_IMPERSONATION_TOKEN` | The operation requires a thread impersonation token. |
| `C0000061` | `STATUS_PRIVILEGE_NOT_HELD` | The caller lacks a required privilege. |
| `C000006A` | `STATUS_WRONG_PASSWORD` | The password is incorrect. |
| `C000006E` | `STATUS_ACCOUNT_RESTRICTION` | An account restriction prevents logon. |
| `C0000079` | `STATUS_INVALID_SECURITY_DESCR` | The security descriptor is invalid. |
| `C000007A` | `STATUS_PROCEDURE_NOT_FOUND` | A required procedure could not be found. |
| `C000007B` | `STATUS_INVALID_IMAGE_FORMAT` | The executable or DLL has an invalid format. Check the file and its architecture. |
| `C000007C` | `STATUS_NO_TOKEN` | The thread has no access token of its own. |
| `C000007F` | `STATUS_DISK_FULL` | The disk is full. |
| `C0000080` | `STATUS_SERVER_DISABLED` | The server is disabled. Sandboxie also uses this when a service request cannot be made. |
| `C000008B` | `STATUS_RESOURCE_NAME_NOT_FOUND` | The named resource is missing from the image. |
| `C000009A` | `STATUS_INSUFFICIENT_RESOURCES` | Windows lacked a required system resource, such as memory. |
| `C00000A0` | `STATUS_MEMORY_NOT_ALLOCATED` | The specified memory region has not been allocated. |
| `C00000A3` | `STATUS_DEVICE_NOT_READY` | The device is not ready. |
| `C00000A5` | `STATUS_BAD_IMPERSONATION_LEVEL` | The impersonation level is unsuitable for the operation. |
| `C00000A6` | `STATUS_CANT_OPEN_ANONYMOUS` | An anonymous token cannot be opened. |
| `C00000A8` | `STATUS_BAD_TOKEN_TYPE` | The operation requires a different type of access token. |
| `C00000AC` | `STATUS_PIPE_NOT_AVAILABLE` | No instance of the named pipe is available. |
| `C00000B0` | `STATUS_PIPE_DISCONNECTED` | The named pipe has been disconnected. |
| `C00000BA` | `STATUS_FILE_IS_A_DIRECTORY` | The caller expected a file but found a directory. |
| `C00000BB` | `STATUS_NOT_SUPPORTED` | The requested operation is unsupported. |
| `C00000C1` | `STATUS_TOO_MANY_COMMANDS` | Too many commands are outstanding. |
| `C00000CE` | `STATUS_TOO_MANY_SESSIONS` | The session limit has been reached. |
| `C00000D4` | `STATUS_NOT_SAME_DEVICE` | The source and destination are on different devices. |
| `C00000E5` | `STATUS_INTERNAL_ERROR` | An internal error occurred. |
| `C00000E9` | `STATUS_UNEXPECTED_IO_ERROR` | An unexpected input or output error occurred. |
| `C00000EF` | `STATUS_INVALID_PARAMETER_1` | The first parameter is invalid. |
| `C00000F0` | `STATUS_INVALID_PARAMETER_2` | The second parameter is invalid. |
| `C00000F1` | `STATUS_INVALID_PARAMETER_3` | The third parameter is invalid. |
| `C00000FF` | `STATUS_BAD_FUNCTION_TABLE` | The function table used for exception handling is invalid. |
| `C0000100` | `STATUS_VARIABLE_NOT_FOUND` | The environment variable was not found. |
| `C0000101` | `STATUS_DIRECTORY_NOT_EMPTY` | The directory must be empty for this operation. |
| `C0000103` | `STATUS_NOT_A_DIRECTORY` | A path component expected to be a directory is a file. |
| `C0000105` | `STATUS_LOGON_SESSION_COLLISION` | The logon session identifier is already in use. |
| `C0000106` | `STATUS_NAME_TOO_LONG` | The name exceeds the permitted length. |
| `C0000108` | `STATUS_CONNECTION_IN_USE` | The connection is already in use. |
| `C000010A` | `STATUS_PROCESS_IS_TERMINATING` | The process is shutting down. |
| `C000010E` | `STATUS_IMAGE_ALREADY_LOADED` | The image is already loaded. |
| `C0000120` | `STATUS_CANCELLED` | The operation was cancelled. |
| `C0000121` | `STATUS_CANNOT_DELETE` | The file cannot be deleted. |
| `C000012A` | `STATUS_THREAD_NOT_IN_PROCESS` | The thread does not belong to the specified process. |
| `C0000135` | `STATUS_DLL_NOT_FOUND` | A required DLL could not be found. |
| `C0000136` | `STATUS_OPEN_FAILED` | An attempt to open the object failed. |
| `C0000139` | `STATUS_ENTRYPOINT_NOT_FOUND` | A required entry point is missing from a DLL. |
| `C0000141` | `STATUS_INVALID_ADDRESS` | The specified address is invalid. |
| `C0000142` | `STATUS_DLL_INIT_FAILED` | A DLL failed to initialize. |
| `C0000148` | `STATUS_INVALID_LEVEL` | The requested operation is invalid at this level. |
| `C0000155` | `STATUS_LOGON_NOT_GRANTED` | The requested logon was not granted. |
| `C000017C` | `STATUS_KEY_DELETED` | The registry key has been marked for deletion. |
| `C0000181` | `STATUS_CHILD_MUST_BE_VOLATILE` | A subkey of a volatile registry key must also be volatile. |
| `C0000193` | `STATUS_ACCOUNT_EXPIRED` | The account has expired. |
| `C0000218` | `STATUS_CANNOT_LOAD_REGISTRY_FILE` | Windows could not load a registry hive file. |
| `C0000225` | `STATUS_NOT_FOUND` | The requested item was not found. |
| `C000022D` | `STATUS_RETRY` | The operation should be retried. |
| `C0000240` | `STATUS_REQUEST_ABORTED` | The request was aborted. |
| `C0000243` | `STATUS_USER_MAPPED_FILE` | A process still has a mapped view of the file. |
| `C0000259` | `STATUS_LICENSE_QUOTA_EXCEEDED` | A license limit has been reached. |
| `C0000280` | `STATUS_REPARSE_POINT_NOT_RESOLVED` | Windows could not resolve a reparse point in the path. |
| `C00002A0` | `STATUS_SERVER_SID_MISMATCH` | The server's security identifier differs from the expected one. |
| `C000046A` | `STATUS_NOT_READ_FROM_COPY` | The read from the specified copy failed. Sandboxie's INI reader also returns this for a failed or incomplete file read. |
| `C0000474` | `STATUS_INVALID_OFFSET_ALIGNMENT` | The offset does not meet the alignment requirement. |
| `C0000476` | `STATUS_OPERATION_IN_PROGRESS` | The operation is already in progress. |
| `C0000485` | `STATUS_FIRMWARE_IMAGE_INVALID` | The firmware image is invalid. During certificate validation, SandMan uses this code for a certificate tied to a particular machine. |
| `C0000503` | `STATUS_CALLBACK_BYPASS` | A callback handled the operation and asked Windows to skip normal processing. |
| `C0000804` | `STATUS_CONTENT_BLOCKED` | Content was blocked. During certificate validation, the certificate has been blocked. |
| `C0000904` | `STATUS_FILE_TOO_LARGE` | The file exceeds the applicable size limit. |
| `C000A000` | `STATUS_INVALID_SIGNATURE` | The signature is invalid. |
