# xl-charset

Decodes windows-1254, iso-8859-9, windows-1252 and iso-8859-1 text to UTF-8, for [xlang](https://github.com/hasirciogluhq/xlang).

[![release](https://github.com/hasirciogluhq/xl-charset/actions/workflows/release.yml/badge.svg)](https://github.com/hasirciogluhq/xl-charset/actions/workflows/release.yml)

## Scope

It is for:

- `windows-1254`, `iso-8859-9`, `windows-1252` and `iso-8859-1` to UTF-8
- Input it cannot decode never stops the program: a broken character becomes `�`, also in an unknown encoding

It is not for:

- Encoding UTF-8 back to these
- Chinese and Japanese encodings, for now

## Status

The project has just started and has no release yet.

## Install

After the first release:

```sh
xl pkg install github.com/hasirciogluhq/xl-charset
```

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems [privately](SECURITY.md).

## License

[Apache License 2.0](LICENSE)
