# Core Concepts

This section explains the fundamental concepts behind Windows syscalls and how **SysCaller** implements them effectively and safely.

---

## Windows Syscalls Explained

Windows syscalls are the low level interface between user-mode applications and the Windows NT kernel. They expose critical system functionality not directly accessible via the standard Win32 API.

---

## Syscall Structure

A typical syscall consists of:

- **Syscall ID**: A unique numeric identifier for each syscall function  
- **Parameters**: Input/output values passed to the syscall  
- **Assembly Stub**: Raw machine code that triggers the transition from user mode to kernel mode

---

## User Mode vs. Kernel Mode

Windows runs in two primary CPU execution rings:

| Mode         | Ring | Description                            |
|--------------|------|----------------------------------------|
| **User Mode**  | 3    | Limited privileges for applications     |
| **Kernel Mode**| 0    | Full system access for the OS core      |

**SysCaller supports both**:

- `Sys` / `Nt*`: user-mode syscall functions  
- `SysK` / `Zw*`: kernel-mode syscall equivalents *(experimental)*

---

## Direct Syscalls vs. Standard API Calls

### Standard Windows API Flow

```plaintext
Application
  ↓
Win32 API (e.g., VirtualAlloc)
  ↓
kernel32.dll → ntdll.dll
  ↓
Syscall stub
  ↓
NT Kernel
```

- Easy to use

- Vulnerable to API hooking

- Involves multiple abstraction layers

---

### Direct Syscall Flow (SysCaller)

```plaintext
Application
  ↓
SysCaller (e.g., SysAllocateVirtualMemory)
  ↓
Direct syscall stub
  ↓
NT Kernel
```

- Bypasses user-mode DLL hooks

- Minimal overhead

- Greater control & stealth

---

## The Syscall ID Problem

One of the major challenges with direct syscalls is version dependent syscall IDs:

- Not officially documented by Microsoft

- Can change between Windows builds

- Hardcoded IDs = fragile & unreliable

---

## SysCaller's Dynamic Offset Solution

SysCaller performs dynamic syscall ID resolution at compile-time:

1. Detects the current Windows version

2. Parses the export table of ntdll.dll

3. Extracts valid syscall IDs via pattern analysis

4. Updates internal syscall mappings automatically

This ensures:

- Cross Version compatibility (Windows 10, 11, etc.)

- Resilience against OS updates

- Avoidance of outdated hardcoded offsets

---

## Key Takeaways

| Concept      | Standard WinAPI | SysCaller (Direct Syscalls) |
|--------------|------|----------------------------------------|
| **Performance Overhead**  | Medium | Low |
| **API Hook Resistance**| Weak | Strong |
| **Version Compatibility**  | Stable | Dynamic (via parsing) |
| **Detection/Evasion**  | Low | High |
| **Customization Flexibility**  | Low | High |