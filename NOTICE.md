# Origin and licence

This repository contains a port for **MediaPortal 1.39** (x86 and x64).

* **Original project:** https://github.com/RickDB/MP1-AudioSwitcher
* **Original licence:** no licence file was found in the original repository - all rights remain with its author. This compatibility port is published with the permission of the repository maintainer; contact the original author before redistributing.
* **Changes in this repository:** target framework set to .NET Framework 4.7.2,
  references switched to the MediaPortal 1.39 assemblies, references to
  assemblies that no longer exist removed (`WindowPlugins`,
  `Microsoft.DirectX*`), SVN placeholders (`$WCREV$`) replaced in
  `AssemblyInfo.cs`, build events that require an SVN/ILMerge toolchain disabled.

The original code is licensed as stated above; these changes are distributed under
the same licence.
