# kmpy-cffi

Kotlin Multiplatform transliteration scaffold for [cffi `v2.1.1`][upstream].

- **Upstream archive**: `cffi-2.1.1.tar.gz`
- **SHA-256**: `dd31f52ea1086513bb9df30f8fcee9b8918323ae067a3d5b78bc826a000712be`
- **License**: `MIT-0`
- **Kotlin namespace**: `io.github.kotlinmania.cffi`
- **Package source root**: `tmp/cffi-2.1.1/src/cffi/` (20 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 56 `.py`, 35 `.c`/`.h`
- **Sibling `kmpy-*` dependencies**: `kmpy-pycparser`

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://pypi.org/project/cffi/
