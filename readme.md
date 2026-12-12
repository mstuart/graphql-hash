<div align="center">
  <img
    src="docs/assets/logo.svg"
    alt="graphql-hash — Generate a deterministic hash of a GraphQL query for caching and persisted queries"
    width="720"
  >
</div>

<p align="center">
  <strong
    >Generate a deterministic hash of a GraphQL query for caching and persisted
    queries</strong
  >
</p>

<p align="center">
  <a href="https://github.com/mstuart/graphql-hash/actions/workflows/main.yml"
    ><img
      src="https://github.com/mstuart/graphql-hash/actions/workflows/main.yml/badge.svg"
      alt="CI"
    ></a
  >
  <a href="LICENSE"
    ><img
      src="https://img.shields.io/badge/license-MIT-blue.svg"
      alt="License: MIT"
    ></a
  >
  <a href="https://www.npmjs.com/package/graphql-hash"
    ><img
      src="https://img.shields.io/npm/v/graphql-hash?label=npm"
      alt="npm"
    ></a
  >
  <a href="https://deepwiki.com/mstuart/graphql-hash"
    ><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a
  >
  <a href="https://socket.dev/npm/package/graphql-hash"
    ><img
      src="https://socket.dev/api/badge/npm/package/graphql-hash"
      alt="Socket"
    ></a
  >
  <img
    src="https://img.shields.io/badge/node-%E2%89%A520-339933.svg"
    alt="Node 20+"
  >
</p>

---

## Install

```sh
npm install graphql-hash
```

## Usage

```js
import graphqlHash from "graphql-hash";

graphqlHash("{ user { name } }");
//=> '2b6fe3dd012d5f8dc524806e42dbdd7e4e6b74088308ce540dbd880f440d021a'

// Whitespace and comments don't affect the hash
graphqlHash(`
	# Fetch user
	{
		user {
			name
		}
	}
`);
//=> '2b6fe3dd012d5f8dc524806e42dbdd7e4e6b74088308ce540dbd880f440d021a' (same hash)
```

## API

### graphqlHash(query, options?)

Returns a hex-encoded hash `string` of the normalized query, not the original source text.

#### query

Type: `string`

The GraphQL query string.

#### options

Type: `object`

##### algorithm

Type: `string`\
Default: `'sha256'`

The hash algorithm to use. Any algorithm supported by `node:crypto` can be used.

### normalizeQuery(query)

Returns a normalized `string` with comments stripped, whitespace collapsed, and spaces removed around structural characters outside string literals. Regular and block string literals retain their original spelling.

The normalizer keeps commas and preserves field order. Equivalent GraphQL operations can therefore produce different hashes. This matters when using the hash as a persisted-query identifier.

#### query

Type: `string`

The GraphQL query string to normalize.

## Related

- [error-serialize](https://github.com/mstuart/error-serialize) - Serialize and deserialize Error objects

## License

MIT
