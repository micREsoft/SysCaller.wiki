# Troubleshooting

This guide addresses common issues users may encounter while working with **SysCaller**, along with step by step solutions, debugging tips, and support resources.

---

## Common Issues

### Build Errors

**Issue:** Visual Studio build fails with assembly errors  
**Solution:**

- Ensure **MASM** is properly installed (part of Visual Studio workload)
- Confirm build **configuration is set to x64**
- Make sure C++ standard is set to **C++17 or higher**

---

**Issue:** CMake configuration fails  
**Solution:**

- Use **CMake 3.14+** for full feature support
- Check that `CMAKE_CXX_STANDARD` is set correctly (17/20/23)
- Ensure all Python dependencies are installed (`pip install -r requirements.txt`)

---

### Validation Errors

**Issue:** Validation check reports many invalid syscalls  
**Solution:**

- Verify that the correct path to `ntdll.dll` is configured in **Settings**
- Confirm you're running on a **supported Windows version**
- Try running the GUI as **Administrator** for better access

---

**Issue:** Syscall IDs not found  
**Solution:**

- Update to the **latest version** of SysCaller
- Check if a **Windows update** recently modified syscall IDs
- Use a disassembler to manually verify **ntdll exports**

---

### Runtime Errors

**Issue:** Syscalls return `STATUS_ACCESS_DENIED`  
**Solution:**

- Make sure your process has **sufficient privileges**
- Ensure your application is **not running under restricted policies**
- Validate that required **handles** have proper **access rights**

---

**Issue:** Syscalls return `STATUS_INVALID_PARAMETER`  
**Solution:**

- Double check all **parameter types and values**
- Validate that structs are correctly **aligned and packed**
- Ensure **pointers** are not `nullptr` and point to valid memory

---

## Debugging Tips

### Diagnosing Syscall Issues

#### Step by Step Verification

1. Start with **simple, non destructive syscalls** (e.g., `SysQuerySystemTime`)
2. Test core functionality like:
   - `SysAllocateVirtualMemory`
   - `SysOpenProcess`
3. Compare behavior to equivalent **Win32 API functions**

---

#### Common Debug Patterns

- Validate **memory region permissions** before use
- Confirm **process/thread handles** are valid
- Always **zero  initialize** `OBJECT_ATTRIBUTES`, `CLIENT_ID`, and related structs

---

### Resolving Obfuscation Problems

#### Start Simple

- Begin with **standard stubs**, without obfuscation
- Gradually enable:
  - **Instruction Obfuscation**
  - **Junk Insertion**
  - **Control Flow Randomization**

#### Obfuscation Compatibility

- Some techniques may be **incompatible with specific EDRs or environments**
- If errors arise:
  - Use a different **technique mix**
  - Adjust **protection level**
  - Try disabling **one feature at a time** to isolate the cause

---

## Support Resources

### Getting Help

- **[GitHub Issues](https://github.com/WindowsAPI/SysCaller/issues)**  
  Report bugs, crashes, and validation problems

- **[GitHub Discussions](https://github.com/WindowsAPI/SysCaller/discussions)**  
  Ask questions, suggest features, or share insights

- **Documentation**
  
  Refer to:

  - This Wiki
  - Header file docs (`Wrapper/include/syscaller.h`)
  - [Windows NT Syscall Documentation](https://ntdoc.m417z.com/)
  - [Windows Kernel Reference](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/_kernel/)
  - [Windows API Reference](https://learn.microsoft.com/en-us/windows/win32/apiindex/windows-api-list)
  - [Windows NT Reference](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/)

- **Examples**  
  Browse `Examples/` for real world use cases and integration patterns

---