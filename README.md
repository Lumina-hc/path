# path

Path utilities for [LuminaLang](https://github.com/Lumina-hc/LuminaLang). All
functions are pure string operations, independent of the current directory and
of whether the host is Windows or Linux. Separators `/` and `\` are both
accepted on input; normalized results use `/`.

## Install

```bash
pho add path
```

## Usage

```lum
use io::println
use path::join, basename, dirname, ext, stem, clean

fn main() i32 {
    println(join("src", "main.lum"))
    println(basename("/a/b/c.txt"))
    println(dirname("/a/b/c.txt"))
    println(ext("archive.tar.gz"))
    println(stem("archive.tar.gz"))
    println(clean("a/./b/../c/"))
    back 0
}
```

```
src/main.lum
c.txt
/a/b
.gz
archive.tar
a/c
```

## API

| Function | Result | Notes |
| -------- | ------ | ----- |
| `is_abs(p) bool` | true for `/x`, `\x`, `C:\x` | uses the first bytes of `p` |
| `to_slash(p) string` | replaces `\` with `/` | no normalization |
| `clean(p) string` | collapses `.`/`..`/empty parts | keeps drive and leading `/`; `""` becomes `"."` |
| `join(a, b) string` | `clean(a + "/" + b)` | if `b` is absolute it replaces `a` |
| `basename(p) string` | last path component | trailing separators are ignored; `"/"` gives `"/"` |
| `dirname(p) string` | parent directory, normalized | `"a"` gives `"."`, `"/a"` gives `"/"` |
| `ext(p) string` | extension including the dot | dotfiles have no extension |
| `stem(p) string` | basename without its extension | |
| `parts(p) string[]` | path components of `clean(p)` | root and drive prefixes are dropped |
| `has_trailing_sep(p) bool` | whether `p` ends with `/` or `\` | |

## License

Apache-2.0
