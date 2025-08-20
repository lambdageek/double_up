# Adding Windows resources to a Rust DLL and EXE

This project creates a dylib crate `double_driver.dll` and a binary crate `double_main.exe` that depends on it.

The build uses the [winresource crate][^1] to set some version info on the .dll and .exe file

[^1]: https://crates.io/crates/winresource

## Expected behavior

The build succeeds. The properties for `double_driver.dll` show its name and version, and the properties for `double_main.exe` show its name and version.

![screenshot of Windows Explorer showing properties for the .exe and .dll files](assets/bin-props.png)

## Actual behavior

The build for `double_main` fails with a linker error:

```text
error: linking with `link.exe` failed: exit code: 1123
  |
  = note: "C:\\Program Files\\Microsoft Visual Studio\\2022\\Enterprise Preview\\VC\\Tools\\MSVC\\14.44.35207\\bin\\HostX64\\x64\\link.exe" "/NOLOGO" "/DEBUGTYPE:CV,FIXUP" "C:\\Users\\alklig\\AppData\\Local\\Temp\\rustcIfx099\\symbols.o" "<10 object files omitted>" "E:\\double_up\\target\\debug\\build\\double_main-d2477beae460098e\\out\\resource.lib" "E:\\double_up\\target\\debug\\deps\\double_driver.dll.lib" "<sysroot>\\lib\\rustlib\\x86_64-pc-windows-msvc\\lib\\std-983caab690c8ff9a.dll.lib" "<sysroot>\\lib\\rustlib\\x86_64-pc-windows-msvc\\lib/{libcompiler_builtins-*}.rlib" "E:\\double_up\\target\\debug\\build\\double_main-d2477beae460098e\\out\\resource.lib" "kernel32.lib" "kernel32.lib" "ntdll.lib" "userenv.lib" "ws2_32.lib" "dbghelp.lib" "/defaultlib:msvcrt" "C:\\Users\\alklig\\AppData\\Local\\Temp\\rustcIfx099\\api-ms-win-core-synch-l1-2-0.dll_imports_indirect.lib" "C:\\Users\\alklig\\AppData\\Local\\Temp\\rustcIfx099\\bcryptprimitives.dll_imports_indirect.lib" "/NXCOMPAT" "/LIBPATH:E:\\double_up\\target\\debug\\build\\double_main-d2477beae460098e\\out" "/LIBPATH:E:\\double_up\\target\\debug\\build\\double_driver-1cb5bf57a3331911\\out" "/OUT:E:\\double_up\\target\\debug\\deps\\double_main.exe" "/OPT:REF,NOICF" "/DEBUG" "/PDBALTPATH:%_PDB%" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\intrinsic.natvis" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\liballoc.natvis" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\libcore.natvis" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\libstd.natvis" "/guard:cf"
  = note: some arguments are omitted. use `--verbose` to show all linker arguments
  = note: CVTRES : fatal error CVT1100: duplicate resource.  type:VERSION, name:1, language:0x0409␍
          LINK : fatal error LNK1123: failure during conversion to COFF: file invalid or corrupt␍
```

## Diagnosis

If we patch `winresource` to use distinct names for the resource libraries based on the crate name,
we can see that `cargo` is calling the linker with both resource libraries, leading to duplicate symbol definitions

```text
error: linking with `link.exe` failed: exit code: 1123
  |
  = note: "C:\\Program Files\\Microsoft Visual Studio\\2022\\Enterprise Preview\\VC\\Tools\\MSVC\\14.44.35207\\bin\\HostX64\\x64\\link.exe" "/NOLOGO" "/DEBUGTYPE:CV,FIXUP" "C:\\Users\\alklig\\AppData\\Local\\Temp\\rustc1n08dF\\symbols.o" "<10 object files omitted>" "E:\\double_up\\target\\debug\\build\\double_main-d2477beae460098e\\out\\resource_double_main.lib" "E:\\double_up\\target\\debug\\deps\\double_driver.dll.lib" "<sysroot>\\lib\\rustlib\\x86_64-pc-windows-msvc\\lib\\std-983caab690c8ff9a.dll.lib" "<sysroot>\\lib\\rustlib\\x86_64-pc-windows-msvc\\lib/{libcompiler_builtins-*}.rlib" "E:\\double_up\\target\\debug\\build\\double_driver-a7b3a32363947eb0\\out\\resource_double_driver.lib" "kernel32.lib" "kernel32.lib" "ntdll.lib" "userenv.lib" "ws2_32.lib" "dbghelp.lib" "/defaultlib:msvcrt" "C:\\Users\\alklig\\AppData\\Local\\Temp\\rustc1n08dF\\api-ms-win-core-synch-l1-2-0.dll_imports_indirect.lib" "C:\\Users\\alklig\\AppData\\Local\\Temp\\rustc1n08dF\\bcryptprimitives.dll_imports_indirect.lib" "/NXCOMPAT" "/LIBPATH:E:\\double_up\\target\\debug\\build\\double_main-d2477beae460098e\\out" "/LIBPATH:E:\\double_up\\target\\debug\\build\\double_driver-a7b3a32363947eb0\\out" "/OUT:E:\\double_up\\target\\debug\\deps\\double_main.exe" "/OPT:REF,NOICF" "/DEBUG" "/PDBALTPATH:%_PDB%" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\intrinsic.natvis" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\liballoc.natvis" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\libcore.natvis" "/NATVIS:<sysroot>\\lib\\rustlib\\etc\\libstd.natvis" "/guard:cf"
  = note: some arguments are omitted. use `--verbose` to show all linker arguments
  = note: CVTRES : fatal error CVT1100: duplicate resource.  type:VERSION, name:1, language:0x0409␍
          LINK : fatal error LNK1123: failure during conversion to COFF: file invalid or corrupt␍


error: could not compile `double_main` (bin "double_main") due to 1 previous error
```