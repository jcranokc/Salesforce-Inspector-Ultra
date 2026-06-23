# Third-Party Notices

This project includes code from the following open source projects:

## Lightning Flow Scanner Core

- **License**: MIT License
- **Copyright**: Flow-Scanner Contributors
- **Source**: https://github.com/Flow-Scanner/lightning-flow-scanner
- **Files**: `addon/lib/flow-scanner-core.js`

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## PrismJS

- **License**: MIT License
- **Copyright**: 2012-2022 Lea Verou, Prism contributors
- **Source**: https://prismjs.com/
- **Files**: `addon/lib/prism/prism.js`, `addon/lib/prism/prism.css`

MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## React & ReactDOM

- **License**: MIT License
- **Copyright**: Meta Platforms, Inc. and affiliates
- **Source**: https://github.com/facebook/react
- **Files**: `addon/react.js`, `addon/react.min.js`, `addon/react-dom.js`, `addon/react-dom.min.js`

MIT License

Copyright (c) Meta Platforms, Inc. and affiliates.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## Salesforce Lightning Design System (SLDS)

- **License**: BSD 3-Clause License
- **Copyright**: Salesforce.com, Inc.
- **Source**: https://github.com/salesforce-designsystem/design-system
- **Files**: `addon/styles/slds/slds.css`, `addon/fonts/`, `addon/symbols.svg`

Copyright (c) 2015-present, Salesforce.com, Inc. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

---

## AI Provider APIs

This extension optionally communicates with third-party AI APIs when the user explicitly configures and triggers AI features. No AI provider code is bundled in this extension — communication is via standard HTTPS REST calls to provider endpoints.

- **Anthropic (Claude)**: https://www.anthropic.com/ — [Terms of Service](https://www.anthropic.com/terms)
- **OpenAI**: https://openai.com/ — [Terms of Use](https://openai.com/policies/terms-of-use)
- **Google (Gemini)**: https://ai.google.dev/ — [Terms of Service](https://ai.google.dev/gemini-api/terms)
- **DeepSeek**: https://www.deepseek.com/ — [Terms of Service](https://www.deepseek.com/terms)

No data is sent to any AI provider unless the user has configured an API key and explicitly triggers an AI feature. See [PRIVACY.md](./PRIVACY.md) for full details.

---

## Apple Safari Web Extension APIs

This extension uses Apple's Safari Web Extension APIs and the `xcrun safari-web-extension-converter` toolchain to package the web extension for Safari on macOS, iOS, and iPadOS. These APIs are part of the Apple SDK and are subject to the [Apple Developer Program License Agreement](https://developer.apple.com/support/terms/).

---

## Upstream Projects

This extension is a derivative work of the following open source projects, all licensed under the MIT License:

- **Salesforce Inspector** by Søren Krabbe and Jesper Kristensen — https://github.com/sorenkrabbe/Chrome-Salesforce-inspector
- **Salesforce Inspector Reloaded** by Thomas Prouvot — https://github.com/tprouvot/Salesforce-Inspector-reloaded
- **Salesforce Inspector Advanced** by Olivier Dufour — https://github.com/dufoli/Salesforce-Inspector-Advanced

See [LICENSE](./LICENSE) for the full MIT license text.