# Third-Party Notices

Aurora Vibra is distributed under the [MIT License](LICENSE). That license covers
the Aurora Vibra source code and the upstream code it derives from — **it does not
cover the third-party components listed below**, which remain under their own terms.

---

## Microsoft Flight Simulator SimConnect (`SimConnect.dll`)

`lib/SimConnect.dll` is a proprietary Microsoft component originating from the
Microsoft Flight Simulator SDK. It is **not** part of Aurora Vibra, is **not**
covered by Aurora Vibra's MIT License, and is not modified by this project.

Its use and redistribution are governed by the
[Microsoft Flight Simulator SDK End User License Agreement](https://docs.flightsimulator.com/msfs2024/html/1_Introduction/SDK_EULA.htm),
not by any license granted here. Nothing in this repository grants you rights to
that file.

### How it is used

The file is embedded into `aurora-vibra.exe` at compile time and written to the
system temporary directory at startup, but only as a **last-resort fallback**.
An existing `SimConnect.dll` is always preferred: the loader first tries a path
configured by the user, then the executable's own directory, then the normal
Win32 search path, and only then falls back to the embedded copy.

The reason a copy is carried at all is that on a machine with only MSFS 2024
installed there is no file under this name to find — the simulator keeps its own
copy as `SimConnect_internal.dll`, and `C:\Program Files\WindowsApps` is not
readable by ordinary processes.

### Provenance

Recorded honestly, because it cannot be established from the file itself:

| | |
|---|---|
| Size | 77,824 bytes |
| SHA-256 | `cae445bddaf35c6f75f01ed415cf708c61fc3a0cbc2412f577f768d82f143b30` |
| Authenticode signature | **None** — the file is not digitally signed |
| Version resource | **Absent** — no `CompanyName`, `LegalCopyright` or `FileVersion` |
| Origin in this repository | Inherited from upstream `ursa-minor-ffb`, commit `7a3013a` (2025-10-06) |
| Originating SDK version | **Unknown** — not recoverable from the binary or from repository history |

Because the file carries no signature and no version metadata, this project cannot
independently attest that it is an unmodified Microsoft binary. It is reproduced
here exactly as inherited from upstream.

### Redistribution status: unresolved

The MSFS SDK EULA permits distribution of "distributable code" but **does not define
that term**, and no Microsoft document identifies `SimConnect.dll` as redistributable.
Requests for an authoritative clarification have been filed on the official MSFS
DevSupport forum and remain **unanswered** as of 2026-07-27:

- [Permission to redistribute SimConnect.dll and Microsoft.FlightSimulator.SimConnect.dll](https://devsupport.flightsimulator.com/t/permission-to-redistribute-simconnect-dll-and-microsoft-flightsimulator-simconnect-dll/18087) (2026-06-22)
- [Redistribution rights for MSFS 2024 native SimConnect.dll](https://devsupport.flightsimulator.com/t/redistribution-rights-for-msfs-2024-native-simconnect-dll/18233) (2026-07-25)

This project makes **no claim** that redistribution is authorised. If Microsoft or
Asobo indicate that it is not permitted, the embedded copy will be removed.

If you are Microsoft or Asobo and want this file removed, please open an issue and
it will be done.

---

## IBM Plex fonts

The interface font files in `assets/fonts/` (IBM Plex Sans and IBM Plex Mono) are embedded in
the executable. They are Copyright 2017 IBM Corp. and are licensed under the SIL Open Font
License, Version 1.1, not under this project's MIT license. The full license text ships next
to the executable as `OFL-IBM-Plex.txt` and is kept in the source tree as
[`assets/fonts/OFL.txt`](assets/fonts/OFL.txt).

---

## Noto Sans CJK font

`assets/fonts/NotoSansCJKsc-UI.otf` is a character-subset build of Noto Sans CJK SC,
embedded to render Simplified Chinese interface text while keeping the executable small.
The original font is part of Google's Noto CJK project and is licensed under the
SIL Open Font License, Version 1.1, not under this project's MIT license. The full license
is kept in the source tree as [`assets/fonts/OFL-NotoSansCJK.txt`](assets/fonts/OFL-NotoSansCJK.txt)
and is also reproduced at the end of this notice, which is included in release archives.

---

## Rust dependencies

All Rust crate dependencies are permissively licensed (MIT, Apache-2.0, or dual
MIT/Apache-2.0). To reproduce a full inventory of the dependency tree and its
licenses from the committed `Cargo.lock`:

```bash
cargo install cargo-license && cargo license --avoid-build-deps
```


---

## Full Noto Sans CJK font license

This Font Software is licensed under the SIL Open Font License,
Version 1.1.

This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL

-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font
creation efforts of academic and linguistic communities, and to
provide a free and open framework in which fonts may be shared and
improved in partnership with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply to
any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software
components as distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to,
deleting, or substituting -- in part or in whole -- any of the
components of the Original Version, by changing formats or by porting
the Font Software to a new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed,
modify, redistribute, and sell modified and unmodified copies of the
Font Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components, in
Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the
corresponding Copyright Holder. This restriction only applies to the
primary font name as presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created using
the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
