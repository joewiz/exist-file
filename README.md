# EXPath File Module for eXist-db

Standalone XAR package implementing the [EXPath File Module 4.0](https://qt4cg.org/specifications/expath-file-40/Overview.html) specification for [eXist-db](https://exist-db.org).

**XQTS compliance:** 183/190 (96.3%)

## Installation

From a GitHub release:

```bash
xst package install https://github.com/joewiz/exist-file/releases/download/v0.9.0-SNAPSHOT/exist-file-0.9.0-SNAPSHOT.xar
```

From a local build:

```bash
mvn package -DskipTests
xst package install target/exist-file-0.9.0-SNAPSHOT.xar
```

## Usage

```xquery
import module namespace exfile = "http://expath.org/ns/file";

(: Read a text file :)
exfile:read-text("/path/to/file.txt")

(: Write text to a file :)
exfile:write-text("/path/to/output.txt", "Hello, World!")

(: List directory contents :)
exfile:list("/path/to/dir")

(: Check if a path exists :)
exfile:exists("/tmp")
```

## Coexistence with eXist's original file module

This module coexists with eXist-db's original file module (`http://exist-db.org/xquery/file`). Both can be used simultaneously:

```xquery
(: EXPath standard — portable across eXist, BaseX, Saxon :)
import module namespace exfile = "http://expath.org/ns/file";
exfile:read-text("/path/to/file.txt")

(: eXist-native — unchanged, fully backward compatible :)
import module namespace file = "http://exist-db.org/xquery/file";
file:read("/path/to/file.txt")
```

The default prefix is `exfile:` to avoid conflicts with the existing `file:` convention. You can use any prefix you want in your imports:

```xquery
import module namespace file = "http://expath.org/ns/file";
file:read-text("/path/to/file.txt")
```

## Functions

| Category | Functions |
|----------|-----------|
| **Properties** | `exists`, `is-dir`, `is-file`, `is-absolute`, `last-modified`, `size` |
| **Read** | `read-text`, `read-text-lines`, `read-binary` (with offset/length) |
| **Write** | `write`, `write-text`, `write-text-lines`, `write-binary` (with offset) |
| **Append** | `append`, `append-binary`, `append-text`, `append-text-lines` |
| **Directories** | `copy`, `move`, `delete`, `create-dir`, `create-temp-dir`, `create-temp-file`, `list`, `children`, `descendants`, `list-roots` |
| **Paths** | `name`, `parent`, `path-to-native`, `path-to-uri`, `resolve-path` |
| **System** | `dir-separator`, `line-separator`, `path-separator`, `temp-dir`, `base-dir`, `current-dir` |

All functions require DBA role.

## Error codes

| Code | Meaning |
|------|---------|
| `exfile:not-found` | Path does not exist |
| `exfile:invalid-path` | Path is malformed |
| `exfile:exists` | Path already exists |
| `exfile:no-dir` | Expected directory, not found |
| `exfile:is-dir` | Expected file, got directory |
| `exfile:unknown-encoding` | Unsupported encoding |
| `exfile:out-of-range` | Offset/length out of bounds |
| `exfile:io-error` | General I/O error |

## Building from source

```bash
# Requires exist-core 7.0.0-SNAPSHOT in local Maven repo
JAVA_HOME=/path/to/java21 mvn clean package -DskipTests
```

## License

LGPL-2.1
