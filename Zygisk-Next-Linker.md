# ZN Linker

ZN Linker 是一个独立于系统 linker 的动态加载器，自 1.3.0 起推出，其设计以提升隐蔽性为目的，避免产生更多扰动和痕迹。

# 更新日志

## 1.4.2

修复 Android 8 和 8.1 上加载自身和模块的问题

## 1.4.1

改进符号查找方式（参见下文）
修复使用 emutls 的模块的问题

## 1.4.0

增加 TLS 重定位支持，编译模块无需打开 -femulated-tls 选项（Android SDK 29+ 默认不打开）

## 1.3.1

该版本中，使用 ZN Linker 的情况下，如果有模块保留在进程中（即，存在模块未使用 zygiskApi->setOption(DLCLOSE_MODULE_LIBRARY) 请求卸载自身），则 ZN 加载器也会保留在内存中。如果开启了匿名内存，则 ZN 加载器相关内存也会被隐藏（该选项对于 ZN 加载器无法实时撤销）。
使用 ZN Linker 的情况下，模块的外部引用 __cxa_atexit, __cxa_finalize, __cxa_thread_atexit_impl 和 dl_iterate_phdr 会被链接到 ZN Linker 内部实现。 dl_iterate_phdr 的内部实现允许模块访问自身和其他模块的 dl_phdr_info ，这允许 libunwind 和 C++ 异常正常工作。

## 1.3.0

目前 ZN Linker 处于实验性阶段，实现了系统 linker 的部分功能，可以加载绝大多数常见 Zygisk 模块。

## 未实现的功能

~~TLS (Thread Local Storage) reolcation~~ ([1.4.0](https://web.archive.org/web/20260708130647/https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.4.0))
~~Android packed relocation~~ ([1.3.0-RC4](https://web.archive.org/web/20260708130647/https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
~~RELR relative relocation~~ ([1.3.0-RC4](https://web.archive.org/web/20260708130647/https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
GNU Symbol Versioning
如果 zygisk 模块使用了上述特性，则可能无法加载。

目前 ZN Linker 只会从 zygisk 模块的动态库中的直接依赖查找符号并进行链接，且所有依赖必须已经由系统加载到内存中，大部分情况下这可以满足需求。

你仍然可以在 zygisk 模块中使用 dlopen 等动态链接库函数，但是目前 ZN Linker 未实现这些函数，因此调用这些函数实际上是调用系统 linker ，通过 dlopen 打开的动态库也将由系统 linker 加载。

我们将在未来逐步开发上述未实现的特性。

## 特色功能

模块将预加载在 zygote，提升应用启动性能；
为模块提供本地 cxa_atexit 实现，避免某些检测。

## 内部细节

### 符号查找

目前，ZN Linker 只使用系统 linker 已加载的库进行符号查找，如果模块依赖于系统未加载的库，则 ZN Linker 不会主动加载。一般而言，在模块加载时系统 linker 已经加载了绝大多数必需的库，包括 libc, libdl, libm, liblog 等。在加载模块动态库时，只有其直接依赖的(DT_NEEDED)且被系统 linker 加载的动态库会被按照声明的顺序加入到查找列表，此外，模块动态库自身和 ZN 内部符号也被加入到查找列表中，且先于 DT_NEEDED 的动态库。请注意，如果模块动态库依赖了未被系统 linker 加载的库，ZN Linker 不会拒绝加载，只会输出一个警告日志。仅当模块所需的符号无法被找到，才会导致模块加载失败。

### 间接依赖

自 ZN 1.4.1 起，ZN Linker 还会将间接依赖加入到符号查找列表中，以与系统 linker 的行为相匹配。这就是说模块依赖的系统库 A ，以及系统库 A 所依赖的系统库 B, C ，或 B, C 的依赖……都会被加入到符号查找列表，即使模块 A 没有直接依赖 B, C 等库。这允许链接到系统 linker 并使用 linker 的导出符号 (__loader_xxx 符号)。间接依赖也需要被系统 linker 加载。

此外，我们发现一些模块使用了不正确的编译方式，比如明明需要使用 c++ 但是却没有链接到 libc++ 的静态库或动态库，导致模块需要一些 cxxabi 符号（如 __cxa_guard_require ）却没有直接通过 DT_NEEDED 依赖 libc++ 而无法链接，这在引入查找间接依赖机制后有所缓解，因为模块可能依赖 liblog 等系统库从而间接依赖系统的 libc++ ，不过我们仍然建议这些模块的开发者使用正确的链接方式，例如建议使用 NDK 编译，从而可以正确链接 static libc++ 。

---

# ZN Linker

Zygisk Next Linker is an builtin dynamic loader designed to operate separately from the system linker. It has been released since version 1.3.0. Its primary goal is to enhance stealth and minimize runtime disturbances or detectable traces.

# Update Notes

## 1.4.2

Fixed an issue with loading self and modules on Android 8 and 8.1.

## 1.4.1

Improved symbol lookup method (see below)
Fixed issues with modules using emutls

## 1.4.0

Added TLS relocation support; the compiled module does not need to enable the -femulated-tls option (Android SDK 29+ does not enable it by default).

## 1.3.1

In this version, when using the ZN Linker, if any module remains in the process (i.e., a module does not request to unload itself using zygiskApi->setOption(DLCLOSE_MODULE_LIBRARY)), the ZN loader will also remain in memory. If anonymous memory is enabled, the memory associated with the ZN loader will also be hidden (this option cannot be revoked in real time for the ZN loader).

When using the ZN Linker, external references to modules __cxa_atexit, __cxa_finalize, __cxa_thread_atexit_impl, and dl_iterate_phdr will be linked into the ZN Linker's internal implementation. The internal implementation of dl_iterate_phdr allows modules to access their own and other modules' dl_phdr_info, which allows libunwind and C++ exceptions to function correctly.

## 1.3.0

It is in an experimental stage in the current version, 1.3.0. It implements part of the functionality of the system linker and is capable of loading most common Zygisk modules.

## Unimplemented features:

TLS (Thread Local Storage) reolcation ([1.4.0](https://web.archive.org/web/20260708130647/https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.4.0))
Android packed relocation ([1.3.0-RC4](https://web.archive.org/web/20260708130647/https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
RELR relative relocation ([1.3.0-RC4](https://web.archive.org/web/20260708130647/https://github.com/Dr-TSNG/ZygiskNext/releases/tag/v1.3.0-RC4))
GNU Symbol Versioning
If a Zygisk module relies on any of the above features, it may fail to load.

At present, ZN Linker only resolves symbols and performs linking from the direct dependencies of a Zygisk module’s shared library. All dependencies must already be loaded into memory by the system. In most cases, this is sufficient for normal operation.

You can still use dynamic linking functions such as dlopen within Zygisk modules. However, since ZN Linker has not yet implemented these functions, such calls are actually handled by the system linker, and any libraries opened through dlopen will also be loaded by the system linker.

We plan to gradually implement the above missing features in future versions.

## Key features

Modules are preloaded into the zygote process to improve application startup performance.
Provides a local implementation of cxa_atexit for modules to help avoid certain detections.

## Internal Details

### Symbol Lookup

Currently, ZN Linker only uses libraries already loaded by the system linker for symbol lookup. If a module depends on a library not loaded by the system linker, ZN Linker will not load it. Generally, the system linker has already loaded most of the necessary libraries, including libc, libdl, libm, and liblog, when a module loads. When loading a module's dynamic library, only its directly dependent (DT_NEEDED) dynamic libraries loaded by the system linker are added to the lookup list in the order of their declaration. Additionally, the module's dynamic library itself and ZN internal symbols are also added to the lookup list, prior to DT_NEEDED dynamic libraries. Note that if a module's dynamic library depends on a library not loaded by the system linker, ZN Linker will not refuse to load it, but will only output a warning log. Module loading will only fail if the required symbols cannot be found.

### Indirect Dependencies

Starting with ZN 1.4.1, ZN Linker also adds indirect dependencies to the symbol lookup list to match the behavior of the system linker. This means that system library A, which a module depends on, and system libraries B and C, which A depends on, or dependencies of B and C, will all be added to the symbol lookup list, even if module A does not directly depend on libraries B, C, etc. This allows linking to the system linker and using the linker's exported symbols (__loader_xxx symbols). Indirect dependencies also need to be loaded by the system linker.

Furthermore, we found that some modules used incorrect compilation methods. For example, they might need to use C++ but fail to link to the libc++ static or dynamic library. This results in modules needing some cxxabi symbols (such as __cxa_guard_require ) but not having a direct dependency on libc++ via DT_NEEDED, thus failing to link. This is somewhat alleviated after introducing the indirect dependency lookup mechanism, because modules might depend on system libraries such as liblog, thus indirectly depending on the system's libc++. However, we still recommend that developers of these modules use correct linking methods, such as using NDK compilation, to correctly link static libc++.