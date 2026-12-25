# tree-sitter-xquery

[![CI](https://github.com/grammar-grove/tree-sitter-xquery/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-xquery/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for XQuery, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [grantmacken/tree-sitter-xquery](https://github.com/grantmacken/tree-sitter-xquery) at commit `85f15e8f`,
without its history, which holds W3C test suite and specification samples. Upstream changes are applied by hand, never
merged; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Coverage and limitations

XQuery 3.1. Not parsed:

- XQuery 4.0 drafts (maps without `map`, `otherwise`, `fn`, string templates, records, numeric separators).
- XQuery Update and Full Text, and vendor syntax: eXist-db `update insert`, MarkLogic `0.9-ml` (`define function`,
  `catch ($e)`, `private`), and `;` between several queries of one `1.0-ml` file.
- A variable followed at once by `:` in a map entry (`map { $key: 1 }`): the colon is read as the start of a
  prefixed name. Write `$key : 1`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
