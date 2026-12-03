# @bufferpunk/classtyping

> JS/TS value objects for typed input validation.

## Features

- Minimal, dependency-free classes for validating data inputs.
- Works in JavaScript and TypeScript; exports small, focused APIs.

## Installation

```bash
npm install @bufferpunk/classtyping
```

## Quick Examples

### Email

```js
import { Email } from '@bufferpunk/classtyping';

const e = new Email('alice@example.com');
console.log(e.toString());      // 'alice@example.com'
console.log(e.local);          // 'alice'
console.log(e.domain);         // 'example.com'
console.log(Email.isValid('x@x.com')); // true
```

## API

... to be documented

## TypeScript

Types are exported so you can use them in TypeScript projects. Example:

```ts
import { Url, type UrlOptions } from '@bufferpunk/classtyping';

const opts: UrlOptions = { protocols: ['https:'], requirePath: true };
if (Url.isValid('https://example.com/a', opts)) {
	const u = new Url('https://example.com/a', opts);
}
```

## Contributing

We're encouraging Contributions, to enrich the types and library.
Add types that the library is missing and send a PR. Thank you.

## License

MIT
