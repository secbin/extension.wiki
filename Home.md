# What is secureBin?
SecureBin is a Google Chrome Extension that interfaces with PasteBin, a popular web-based clipboard. Users can type in text and have it automatically encrypted using an algorithm of their choice. Users can gain access to the ciphertext on another device by providing a decryption key and a PasteBin URL, which will then decrypt the plaintext to the user. In addition to typing text, a user can also choose to encrypt text locally by selecting it on their page and right-clicking.

<img width="640" src="https://raw.githubusercontent.com/wiki/secbin/extension/images/hero_v2.png" alt="SecureBin v2 panel open over a webpage">

## Goal
The goal of secureBin is to provide an extra level of privacy with 3rd party services you may use. We have natively integrated the PasteBin api to allow users to quickly upload and share encrypted text. Users also have the ability to encrypt text to their clipboard and share it with other 3rd party services like WhatsApp, Email, Etc.

## What's new in v2
Version 2 is a complete rewrite of the extension (React 19, TypeScript, Vite):

* Works as a full Pastebin client even without encryption — posting, formats, expiry, visibility, and account management (the official Pastebin extension is no longer on the Chrome Web Store)
* A real code editor (CodeMirror 6) with syntax highlighting and automatic language detection
* Paste metadata controls — title, format, expiry, and public/unlisted visibility
* An in-page panel injected into any website (toolbar click or right-click → "Open in Editor"), plus quick-post for a selection
* Unified history of pastes, encryptions, and drafts; connect your PasteBin account to manage cloud pastes
* Light and dark themes, keyboard shortcuts (⌘/Ctrl+Enter to send, ⌘/Ctrl+Shift+E to toggle encryption)
* Encryption moved from the Forge library to the browser's native Web Crypto API

## Disclaimer
secureBin is not designed to protect against those with physical access to your computer. Due to the nature of extension storage in Chrome, any data that is stored in the extensions history or settings tab are stored unencrypted.

## Security Overview
secureBin v2 is built on the browser's native [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) (`crypto.subtle`) — all encryption and decryption happens locally, in your browser. Earlier versions used the open source [Forge Crypto Library](https://github.com/digitalbazaar/forge).

### Encryption Modes:
secureBin supports AES symmetric encryption in two modes for new content:
* GCM (Default — authenticated encryption)
* CTR

Supported key lengths are: 128, 192, 256.

Ciphertexts created with CBC in earlier versions can still be decrypted, but CBC is no longer offered for new encryptions because it lacks an authentication tag and is vulnerable to padding-oracle attacks.

### Usage

When encrypting, users receive a randomly generated passkey or can enter their own. The passkey is used along with a randomly generated 128-bit salt to derive a key using [PKCS5/PBKDF2](https://www.ietf.org/rfc/rfc2898.txt) (SHA-256).

<img width="300" src="https://raw.githubusercontent.com/wiki/secbin/extension/images/encrypt_dialog_v2.png" alt="Encryption Prompt screen">

After Encryption, the following cipher text will be generated and displayed to the user.

<img width="300" src="https://raw.githubusercontent.com/wiki/secbin/extension/images/result_v2.png" alt="Resulting cipher text with Pastebin link and passkey">

What is public?
* Cipher Text
* Encryption Mode
* IV
* Tag (Only with GCM Mode)
* Salt (Only with Password Encryption)
* Key Length (Only with Password Encryption)

What Is private?
* Key

## Design Decisions
### Browser Cryptography
One of the issues with developing SecureBin was navigating how to achieve our goal of security without compromising the system with a poor implementation. This led us like most software engineers to Stack Overflow which was filled with conflicting opinions on the usefulness of JavaScript Cryptography.

### The State of JavaScript Cryptography
There are two competing trains of thought on JavaScript cryptography. It is either useless or provides another way to tackle security.

#### Against
The main argument against this is how to ensure that the JavaScript code being used is not modified in transit via a man-in-the-middle attack. In fact, a malicious actor would only need to insert a `<Script>` tag in order to compromise the security of the system [1]. Other arguments focus on a lack of native primitives for cryptography, although that is no longer the case with the development of Web Crypto [2].

#### In Favor of
While JavaScript Cryptographic will not provide security if the network or server is compromised, it does provide security for local services like extensions which do not need to worry about man-in-the-middle attacks [3].


### Using JS Crypto Safely
To mitigate the issue of JS transmission we developed SecureBin as a local extension that encrypts user data locally. Since v2 the cryptography itself is the browser's own Web Crypto implementation rather than a bundled JavaScript library, which removes the crypto code from the extension bundle entirely. SecureBin is open source and can be examined by anyone to validate the security of the system.



[1] https://web.archive.org/web/20160305004110/https://www.nccgroup.trust/us/about-us/newsroom-and-events/blog/2011/august/javascript-cryptography-considered-harmful/ <br>
[2] https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API <br>
[3] https://vnhacker.blogspot.com/2014/06/why-javascript-crypto-is-useful.html <br>
[4] https://rdist.root.org/2014/06/23/in-defense-of-javascript-crypto/ <br>
[5] https://developer.ibm.com/articles/secure-javascript-applications-with-web-crypto-api/ <br>
