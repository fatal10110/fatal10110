# Hi, I'm Artur

I build tools for testing Redis-compatible applications and decoding game textures with WebAssembly.

## Decode game textures in JavaScript

**[texture2ddecoder-wasm](https://github.com/fatal10110/texture2ddecoder-wasm)** brings Texture2DDecoder to the browser and Node.js. Decode ASTC, BCn, ETC, PVRTC, and Crunch textures without a native build toolchain. Includes TypeScript definitions.

[Try the browser demo](https://fatal10110.github.io/texture2ddecoder-wasm/) · [Quick start](https://github.com/fatal10110/texture2ddecoder-wasm/blob/main/QUICK_START.md) · [npm](https://www.npmjs.com/package/texture2ddecoder-wasm)

```sh
npm install texture2ddecoder-wasm
```

## Test with your real Redis client

**[js-redis-server](https://github.com/fatal10110/js-redis-server)** is an in-memory Redis-compatible server for Node.js tests. Connect your existing ioredis or node-redis client over a real socket, without installing Redis. Supports standalone and cluster modes, plus Lua scripting.

[Try the browser demo](https://fatal10110.github.io/js-redis-server/) · [Test examples](https://github.com/fatal10110/js-redis-server#use-as-a-redis-mock-in-tests) · [npm](https://www.npmjs.com/package/js-redis-server)

```sh
npm install --save-dev js-redis-server
```

## Embed Redis-style Lua scripting

**[lua-redis-wasm](https://github.com/fatal10110/lua-redis-wasm)** powers scripting in js-redis-server. Use the Lua 5.1 engine separately when you need binary-safe arguments, Redis libraries, and JavaScript callbacks for Redis commands.

[API and examples](https://github.com/fatal10110/lua-redis-wasm#quick-start) · [npm](https://www.npmjs.com/package/lua-redis-wasm)

## Feedback welcome

Trying one of these in your project? Open an issue in its repository with your use case, a bug reproduction, or a missing example. If a project is useful to you, a star helps others find it.
