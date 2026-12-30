# Third-party notices

Music On LAN is the property of its author, all rights reserved (see the file `LICENSE.txt` shipped with the application, `LICENSE` in the source code). The package includes the following third-party components, which keep their own licenses. The license text of each one is also shipped inside the package, next to the component.

## Components included in the package

| Component | Version | License |
| --- | --- | --- |
| @stablelib/aead | 1.0.1 | MIT |
| @stablelib/binary | 1.0.1 | MIT |
| @stablelib/bytes | 1.0.1 | MIT |
| @stablelib/chacha | 1.0.1 | MIT |
| @stablelib/chacha20poly1305 | 1.0.1 | MIT |
| @stablelib/constant-time | 1.0.1 | MIT |
| @stablelib/hash | 1.0.1 | MIT |
| @stablelib/hkdf | 1.0.1 | MIT |
| @stablelib/hmac | 1.0.1 | MIT |
| @stablelib/int | 1.0.1 | MIT |
| @stablelib/keyagreement | 1.0.1 | MIT |
| @stablelib/poly1305 | 1.0.1 | MIT |
| @stablelib/random | 1.0.1 | MIT |
| @stablelib/sha256 | 1.0.1 | MIT |
| @stablelib/wipe | 1.0.1 | MIT |
| @stablelib/x25519 | 1.0.1 | MIT |

Source: <https://github.com/StableLib/stablelib> (Copyright (C) 2016 Dmitry Chestnykh).

## License text (MIT), common to the components above

This software is licensed under the MIT license:

Copyright (C) 2016 Dmitry Chestnykh

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Code derived from other projects (as declared by the components)

- **@stablelib/constant-time** includes code derived from the Go standard library: Copyright (c) 2012 The Go Authors. All rights reserved. BSD-3-Clause license; the full text is shipped in the package, in the license file of the component.
- **@stablelib/poly1305** and **@stablelib/x25519** include code derived from **TweetNaCl.js** (<https://tweetnacl.js.org>, public domain, written by Dmitry Chestnykh, Devi Mandiri, AndSDev, derived from TweetNaCl by Bernard van Gastel, Daniel J. Bernstein, Peter Schwabe, Sjaak Smetsers, Tanja Lange and Wesley Janssen).
- **@stablelib/poly1305** also includes **Poly1305-donna** by Andrew Moon (<https://github.com/floodyberry/poly1305-donna>, MIT or public domain).

## QR code of the diagnostic report

qrcode-generator 1.4.4, Copyright (c) 2009 Kazuhiko Arase, MIT license (text above). Source: <https://github.com/kazuhikoarase/qrcode-generator>. The word "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.

## Clock filter

`service/sendspin-time-filter.js` uses ideas and names of the time filter of the Sendspin libraries, aiosendspin and sendspin-js (<https://github.com/Sendspin>, Copyright Sendspin Protocol Authors), Apache License 2.0. It has been changed: the estimate is computed in another way. The text of the license is in `APACHE-2.0.txt`.

## Provided by the TV, not included

The webos-service module and the web engine are provided by LG webOS on the TV.

## Names

"Music Assistant" and "Home Assistant" are names of their respective projects; "LG" and "webOS" are trademarks of LG Electronics. Music On LAN is an independent project, not affiliated with or endorsed by them. These names are used only to describe compatibility.
## Weather data

The weather shown with a chosen city comes from [Open-Meteo.com](https://open-meteo.com/), used under the Creative Commons Attribution 4.0 International licence (<https://creativecommons.org/licenses/by/4.0/>). The application rounds the temperature and turns the weather code into an icon. No Open-Meteo code is included in the package.
