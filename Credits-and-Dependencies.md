# Credits and Dependencies

DSDWeb's own code is [GPL-3.0-or-later](https://github.com/ilazim/DSDWeb/blob/main/LICENSE). The [third-party notices](https://github.com/ilazim/DSDWeb/blob/main/THIRD_PARTY_NOTICES.md) record native revisions, inherited terms, fixture provenance and open licensing questions. Individual components also retain their own notices.

## Decoder, radio and bridge

| Upstream project | Role and license |
| --- | --- |
| [dsd-neo](https://github.com/arancormonk/dsd-neo) | Browser decoder and upstream replay fixtures. GPL-3.0-or-later project code; [upstream component and fixture notices](https://github.com/arancormonk/dsd-neo/blob/da2d7fdfbd1d994d9ad3a364a18a981f1afe95b6/THIRD_PARTY.md) apply. |
| [DSD-FME](https://github.com/lwvmobile/dsd-fme/blob/audio_work/COPYRIGHT) and [DSD](https://github.com/szechyjs/dsd/blob/master/COPYRIGHT) | Decoder lineage, via dsd-neo. See their mixed upstream notices (including permissive DSD terms and GPL notices for specific files). |
| [mbelib-neo](https://github.com/arancormonk/mbelib-neo) and [pffft-neo](https://github.com/arancormonk/pffft-neo) | Voice and FFT components. GPL-2.0-or-later project contributions; see the third-party notices for ISC, inherited FFT terms and separately documented ETSI data. |
| [Codec2](https://github.com/drowe67/codec2) and [libsndfile](https://github.com/libsndfile/libsndfile) | M17 voice (LGPL-2.1 with component notices) and audio files (LGPL-2.1-or-later with component notices). |
| [TETRA_crypto](https://github.com/MidnightBlueLabs/TETRA_crypto) | Apache-2.0 sources from Midnight Blue; separate from the ETSI speech data. |
| [Emscripten](https://github.com/emscripten-core/emscripten/blob/7.0.5/LICENSE) | WebAssembly compiler toolchain, MIT or University of Illinois/NCSA. |
| [WebRTLSDR](https://github.com/jtarrio/webrtlsdr) | WebUSB RTL-SDR support, Apache-2.0. |
| [Go](https://go.dev/) and [Gorilla WebSocket](https://github.com/gorilla/websocket/tree/v1.5.3) | Bridge language and standard library (BSD-3-Clause) and its direct WebSocket dependency (BSD-2-Clause). See [`bridge/go.mod`](https://github.com/ilazim/DSDWeb/blob/main/bridge/go.mod). |

## Browser and development

| Upstream project | Role and license |
| --- | --- |
| [React and React DOM](https://react.dev/), [Radix Primitives](https://github.com/radix-ui/primitives), [Zustand](https://github.com/pmndrs/zustand) | UI, widgets and state, MIT. |
| [Zod](https://zod.dev/), [idb](https://github.com/jakearchibald/idb), [Supabase JS](https://github.com/supabase/supabase-js) | Validation (MIT), IndexedDB wrapper (ISC), signaling and optional account integration (MIT). |
| [QR Code Generator](https://github.com/kazuhikoarase/qrcode-generator), [xlsx-format](https://github.com/sebastian-software/xlsx-format) | Invite QR codes (MIT) and Heard workbook writer (Apache-2.0). |
| [Cascadia Mono](https://github.com/microsoft/cascadia-code), packaged by [Fontsource](https://fontsource.org/fonts/cascadia-mono) | Self-hosted font subsets, OFL-1.1. |
| [Vite](https://vite.dev/), [Vite React plugin](https://github.com/vitejs/vite-plugin-react), [Vite static copy plugin](https://github.com/sapphi-red/vite-plugin-static-copy), [Tailwind CSS and its Vite integration](https://tailwindcss.com/) | Web build, MIT. |
| [TypeScript](https://www.typescriptlang.org/), [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) | Compiler (Apache-2.0) and type packages for Node, React and WebUSB (MIT). |
| [Playwright](https://playwright.dev/), [Vitest](https://vitest.dev/), [Testing Library](https://testing-library.com/), [jsdom](https://github.com/jsdom/jsdom) | Browser and unit tests. Playwright is Apache-2.0; Vitest, Testing Library packages and jsdom are MIT. |
| [fake-indexeddb](https://github.com/dumbmatter/fakeIndexedDB), [PGlite](https://pglite.dev/) | IndexedDB and PostgreSQL test support, Apache-2.0. |
| [node-usb](https://github.com/node-usb/node-usb-rs), [esbuild](https://github.com/evanw/esbuild) | USB and bundling in the feasibility spike, MIT. |
| [Node.js](https://nodejs.org/), [Corepack](https://github.com/nodejs/corepack), [pnpm](https://pnpm.io/), [Caddy](https://github.com/caddyserver/caddy) | JavaScript and package tooling (MIT, with Node.js component notices); Caddy serves the Docker build (Apache-2.0). |

For exact web package versions and transitive packages, see the [workspace manifests](https://github.com/ilazim/DSDWeb/tree/main/packages), [web manifest](https://github.com/ilazim/DSDWeb/blob/main/apps/web/package.json), and [pnpm lockfile](https://github.com/ilazim/DSDWeb/blob/main/pnpm-lock.yaml). The rows above cover direct dependencies and selected toolchain components; the relevant upstream files supply full notices.

## Published Android preview

The [0.3.0 tagged Android manifest](https://github.com/ilazim/DSDWeb/blob/android-v0.3.0-preview/apps/android/app/build.gradle.kts) records the direct build and test dependencies. The [Android release documentation](https://github.com/ilazim/DSDWeb/blob/android-v0.3.0-preview/apps/android/README.md#native-dependency) links exact WebRTC revisions and license files.

- [Kotlin](https://github.com/JetBrains/kotlin), [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines), [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization), [AndroidX](https://github.com/androidx/androidx) (Compose, Activity, Lifecycle and CameraX), [ZXing](https://github.com/zxing/zxing), and [OkHttp](https://github.com/square/okhttp) (including its test helpers): Apache-2.0.
- [WebRTC SDK for Android](https://github.com/webrtc-sdk/android): MIT packaging, BSD-3-Clause native WebRTC artifact. [Bouncy Castle](https://github.com/bcgit/bc-java/blob/r1rv83/LICENSE.md): Bouncy Castle license (MIT-style).
- [Gradle](https://github.com/gradle/gradle/blob/v8.11.1/LICENSE) and the [Android Gradle Plugin](https://developer.android.com/build/releases/gradle-plugin): Android build tooling; Gradle is Apache-2.0. [JUnit 4](https://github.com/junit-team/junit4/blob/r4.13.2/LICENSE-junit.txt): Eclipse Public License 1.0.

See [Building and Contributing](Building-and-Contributing) or [Mobile and Android](Mobile-and-Android).
