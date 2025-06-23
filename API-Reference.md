# API Reference

The **SysCaller SDK** exposes hundreds of NT native syscall wrappers, organized across functional domains such as memory, processes, files, and security. This reference outlines naming conventions, categories, usage examples, and error handling strategies.

---

## Function Categories

SysCaller organizes its functions into logical groups based on the NT subsystem they target:

### Memory Management

- **Virtual Memory**  
  Allocate, free, protect, and query memory using syscalls like:
  - `SysAllocateVirtualMemory`
  - `SysFreeVirtualMemory`
  - `SysProtectVirtualMemory`

- **Physical Memory**  
  Access or map physical memory (requires kernel access)

- **Memory Information**  
  - `SysQueryVirtualMemory`
  - `SysReadVirtualMemory`
  - `SysWriteVirtualMemory`

---

### Process and Thread Management

- **Process Control**  
  Create, open, or terminate processes  
  - `SysCreateProcess`
  - `SysOpenProcess`
  - `SysTerminateProcess`

- **Thread Operations**  
  Manage threads directly via syscalls  
  - `SysCreateThread`
  - `SysSuspendThread`

- **Job Objects**  
  Group processes and apply resource constraints  
  - `SysCreateJobObject`

---

### File System Operations

- **File Access**  
  Read, write, and manage files  
  - `SysCreateFile`
  - `SysReadFile`
  - `SysWriteFile`

- **Directory Operations**  
  - `SysCreateDirectoryObject`
  - `SysQueryDirectoryFile`

- **File Information**  
  - `SysQueryInformationFile`
  - `SysSetInformationFile`

---

### Registry Operations

- **Key Management**  
  - `SysOpenKey`
  - `SysCreateKey`
  - `SysDeleteKey`

- **Value Management**  
  - `SysSetValueKey`
  - `SysQueryValueKey`

- **Enumeration**  
  - `SysEnumerateKey`
  - `SysEnumerateValueKey`

---

### Security and Permissions

- **Access Tokens**  
  - `SysOpenProcessToken`
  - `SysDuplicateToken`

- **Security Descriptors**  
  - `SysQuerySecurityObject`
  - `SysSetSecurityObject`

- **Privileges**  
  - `SysAdjustPrivilegesToken`
  - `SysPrivilegeCheck`

---

### Device and Driver Operations

- **Device Communication**  
  - `SysDeviceIoControlFile`

- **Driver and Device Management**  
  - `SysLoadDriver`
  - `SysQuerySystemInformation`

---

## Function Naming Convention

| Convention       | Meaning                        | Example                     |
|------------------|---------------------------------|-----------------------------|
| `Sys[Function]`   | user-mode (Nt*) syscall wrapper | `SysAllocateVirtualMemory` |
| `SysK[Function]`  | kernel-mode (Zw*) syscall stub  | `SysKTerminateProcess`     |

---

## Memory Management Example

```cpp
NTSTATUS SysAllocateVirtualMemory(
    HANDLE ProcessHandle,
    PVOID* BaseAddress,
    ULONG_PTR ZeroBits,
    PSIZE_T RegionSize,
    ULONG AllocationType,
    ULONG Protect
);
```

**Parameters:**

- `ProcessHandle`: Handle to target process
- `BaseAddress`: Returns base of allocated region
- `ZeroBits`: High-order address bits that must be zero
- `RegionSize`: Pointer to requested size of memory
- `AllocationType`: Flags like `MEM_COMMIT`, `MEM_RESERVE`
- `Protect`: Memory protection like `PAGE_READWRITE`

**Return:**  
`NTSTATUS` result | use `NT_SUCCESS(status)` to validate.

---

## Process Management Example

```cpp
NTSTATUS SysOpenProcess(
    PHANDLE ProcessHandle,
    ACCESS_MASK DesiredAccess,
    POBJECT_ATTRIBUTES ObjectAttributes,
    PCLIENT_ID ClientId
);
```

**Parameters:**

- `ProcessHandle`: Out pointer to resulting handle
- `DesiredAccess`: Requested access flags (e.g. `PROCESS_ALL_ACCESS`)
- `ObjectAttributes`: Optional pointer to `OBJECT_ATTRIBUTES`
- `ClientId`: Specifies target process/thread by ID

**Return:**  
`NTSTATUS` status indicating success or failure.

---

## Error Handling

SysCaller functions return `NTSTATUS` codes, which you should always check using:

```cpp
if (!NT_SUCCESS(status)) {
    // Handle error
}
```

---

### Common NTSTATUS Values

| Status                      | Meaning                             |
|-----------------------------|-------------------------------------|
| `STATUS_SUCCESS`            | Operation completed successfully    |
| `STATUS_INVALID_PARAMETER`  | One or more inputs are invalid      |
| `STATUS_ACCESS_DENIED`      | Caller lacks permissions            |
| `STATUS_INVALID_HANDLE`     | A handle passed was invalid         |
| `STATUS_INSUFFICIENT_RESOURCES` | System ran out of memory/resources |

---

### Error Handling Example

```cpp
NTSTATUS status = SysAllocateVirtualMemory(
    processHandle,
    &baseAddress,
    0,
    &regionSize,
    MEM_COMMIT | MEM_RESERVE,
    PAGE_READWRITE
);

if (!NT_SUCCESS(status)) {
    switch (status) {
        case STATUS_INVALID_PARAMETER:
            // Handle invalid input
            break;
        case STATUS_ACCESS_DENIED:
            // Handle permission issue
            break;
        case STATUS_INSUFFICIENT_RESOURCES:
            // System out of memory
            break;
        default:
            // Catch all error handler
            break;
    }
}
```

---