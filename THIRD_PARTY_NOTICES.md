# Third-party notices

This file records the third-party works bundled in `index.html`. The license for this project is in `LICENSE`.

## Three.js r170

`index.html` bundles Three.js r170. The revision is the string `170` inside the bundled script. The comment immediately above that script calls it a bundled subset of three.js r170 used by this model.

That comment is not the MIT license. It is only:

```
Copyright 2010-2024 three.js authors. MIT License: https://github.com/mrdoob/three.js/blob/dev/LICENSE
```

The model code later in `index.html` uses this copy for the 3D view. The full MIT text for the bundled r170 sources is below. It is the Three.js `LICENSE` at tag r170. That tag's copyright line is 2010-2024.

```
The MIT License

Copyright © 2010-2024 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

## Embedded fonts

`index.html` embeds three WOFF2 faces as `data:` URLs in `@font-face` rules. The comment above those rules names Barlow Condensed, IBM Plex Sans, and IBM Plex Mono and says they are under the SIL Open Font License. The name tables do not contain the license text. Each copyright line and license URL below is copied from that face's name table (platform 3, encoding 1, language 1033).

Names used only as CSS fallbacks (`Arial Narrow`, `Arial`, `system-ui`, `Segoe UI`, `ui-monospace`, `Consolas`) are not files in this repository.

### Barlow Condensed

- Where: `@font-face` with `font-family: 'Barlow Condensed'` and `font-weight: 600`, used by `--f-display`.
- Full name: Barlow Condensed SemiBold
- Version: Version 1.408
- PostScript name: BarlowCondensed-SemiBold
- Copyright: Copyright 2017 The Barlow Project Authors (https://github.com/jpt/barlow)
- License URL stored in the font: http://scripts.sil.org/OFL

This Font Software is licensed under the SIL Open Font License, Version 1.1. This license is copied below, and is also available with a FAQ at: http://scripts.sil.org/OFL

### IBM Plex Mono

- Where: `@font-face` with `font-family: 'IBM Plex Mono'` and `font-weight: 500`, used by `--f-mono`.
- Full name: IBM Plex Mono Medium
- Version: Version 2.3
- PostScript name: IBMPlexMono-Medium
- Copyright: Copyright 2017 IBM Corp. All rights reserved.
- License URL stored in the font: http://scripts.sil.org/OFL

This Font Software is licensed under the SIL Open Font License, Version 1.1. This license is copied below, and is also available with a FAQ at: http://scripts.sil.org/OFL

### IBM Plex Sans

- Where: `@font-face` with `font-family: 'IBM Plex Sans'` and `font-weight: 400 700`, used by `--f-body`.
- Full name: IBM Plex Sans Regular
- Version: Version 3.201
- PostScript name: IBMPlexSans-Regular
- Copyright: Copyright 2019 IBM Corp. All rights reserved.
- License URL stored in the font: http://scripts.sil.org/OFL
- The same name table lists a Weight axis: Thin, ExtraLight, Light, Regular, Medium, SemiBold, and Bold. The face rule asks for weights 400 through 700.

This Font Software is licensed under the SIL Open Font License, Version 1.1. This license is copied below, and is also available with a FAQ at: http://scripts.sil.org/OFL

## SIL Open Font License 1.1

The following license applies to each embedded face above.

```
-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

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
```
