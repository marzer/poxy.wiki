# `poxy.toml` options

Give toml++'s [poxy.toml](https://github.com/marzer/tomlplusplus/blob/master/docs/poxy.toml) a look if you just want a
self-contained example to copy-and-paste from. Otherwise:

----
### `aliases`
Doxygen `@command` aliases.  

**Schema:**  
A table containing `alias` => `substitution` mappings.

**Example:**  
```toml
[aliases]
'make_link{1}' = '<a href="\1">\1</a>'
'make_link{2}' = '<a href="\1">\2</a>'
```

**Related Doxygen option:**  
[ALIASES](https://www.doxygen.nl/manual/config.html#cfg_aliases)

<br>

----
### `autolinks`
Adds additional automatic hotlinking beyond what Doxygen and tagfiles can provide alone.

**Schema:**  
A table containing `regex` => `uri` mappings. `uri` can be local or a fully-qualified external link.

**Example:**  
```toml
[autolinks]
'(?:toml::)?parse[_ ]results?' = 'classtoml_1_1parse__result.html'
'(?:toml::)?parse[_ ]errors?'  = 'classtoml_1_1parse__error.html'
'(?:toml::)?node[_ ]views?'    = 'classtoml_1_1node__view.html'
```

<br>

----
### `badges`
Adds shields.io-style badges under your main page's banner image.

**Schema:**  
A table containing `description` => `[ image, uri ]` mappings. `image` can be local or a fully-qualified external link.

**Example:**  
```toml
[badges]
'C++20'       = [ 'badge-C++20.svg', 'https://en.cppreference.com/w/cpp/compiler_support' ]
'TOML v1.0.0' = [ 'badge-TOML.svg', 'https://toml.io/en/v1.0.0' ]
```

<br>

----
### `cpp`
Specifies the minimum C++ version your project targets. Effects:
- Adds a badge under your main page's banner image
- Dictates which [C++ feature test macros] are fed to Doxygen's preprocessor

**Schema:**  
A `string` or `integer` containing the C++ standard year as YYYY or YY, e.g. `2003`, `17`, `'20'`, etc.

**Default:**  
The current three-yearly C++ standard as if by `(current year - 2)`.

**Example:**  
```toml
cpp = 17
```

<br>

----
### `defines`
Specifies additional macros to pass to Doxygen's preprocessor. Also makes these definitions known to the syntax highlighter.

**Schema:**  
A table containing `macro` => `expansion` mappings.

**Example:**  
```toml
[defines]
'TOML_ASYMMETRICAL_EQUALITY_OPS(...)' = 'static_assert(true)'
'TOML_ABI_NAMESPACE_START(...)'       = 'static_assert(true)'
'TOML_ABI_NAMESPACE_BOOL(...)'        = 'static_assert(true)'
```

**Related Doxygen option:**  
[PREDEFINED](https://www.doxygen.nl/manual/config.html#cfg_predefined)

**ℹ&#xFE0F; Note:**  
In addition to the [C++ feature test macros], Poxy automatically defines many 'built-in' macros for you:
| macro                     | expansion                            |
|---------------------------|--------------------------------------|
|`NDEBUG`                   | 1                                    |
|`DOXYGEN`                  | 1                                    |
|`__DOXYGEN__`              | 1                                    |
|`__doxygen__`              | 1                                    |
|`__POXY__`                 | 1                                    |
|`__poxy__`                 | 1                                    |
|`__has_include(...)`       | 0                                    |
|`__has_attribute(...)`     | 0                                    |
|`__has_cpp_attribute(...)` | 999999                               |
|`__cplusplus`              | the standard value per [`cpp`](#cpp) |

<br>

Poxy will also use any `PREDEFINED` values it finds in neighbouring `Doxyfile` or `Doxyfile-mcss` files.

<br>

----
### `description`
A brief description of the project.

**Schema:**  
A `string`.

**Example:**  
```toml
description = 'TOML for modern C++'
```

**Related Doxygen option:**  
[PROJECT_BRIEF](https://www.doxygen.nl/manual/config.html#cfg_project_brief)

**ℹ&#xFE0F; Note:**  
Poxy will attempt to derive the value from neighbouring `Doxyfile` or `Doxyfile-mcss` files if this property is not
explicitly specified in `poxy.toml`.

<br>

----
### `examples`
A table of nested options relating to example code sources. See the specific entries below.

<br>

----
### `examples.paths`
### `examples.recursive_paths`
### `examples.patterns`

Specifies the input paths and file path filter patterns used by Doxygen to discover example code specified using
`@include`, `@snippet`, etc. Directories specified using `recursive_paths` are searched recursively, while those
specified using `paths` are only subject to shallow searches.

**Schema:**  
A single `string` or an array of `strings`.  

**Default:**  
- `paths` and `recursive_paths`: No paths are specified by default.
- `patterns`: `*` (all files are matched)

**Example:**  
```toml
[examples]
paths           = '../examples'
recursive_paths = [ '../../include', '../../src' ]
patterns        = [ '*.h' , '*.cpp' ]
```

**Related Doxygen options:**  
[EXAMPLE_PATH](https://www.doxygen.nl/manual/config.html#cfg_example_path)  
[EXAMPLE_RECURSIVE](https://www.doxygen.nl/manual/config.html#cfg_example_recursive)  
[EXAMPLE_PATTERNS](https://www.doxygen.nl/manual/config.html#cfg_example_patterns)  

<br>

----
### `extra_files`
A list of local files to copy verbatim to the output `html` directory.

**Schema:**  
A single `string` or an array of `strings`.  

**Example:**  
```toml
extra_files = [
    'images/banner_small.png',
    'images/badge-awesome.svg',
    'images/badge-TOML.svg',
    'images/badge-C++20.svg'
]
```

**Related Doxygen option:**  
[HTML_EXTRA_FILES](https://www.doxygen.nl/manual/config.html#cfg_html_extra_files)  

<br>

----
### `favicon`
Path to the icon file to use as the HTML site's favicon.

**Schema:**  
A `string`.

**Example:**  
```toml
favicon = 'images/favicon.ico'
```

**Related m.css option:**  
[M_FAVICON](https://mcss.mosra.cz/documentation/doxygen/#configuration)  

<br>

----
### `generate_tagfile`
Specifies whether a doxygen tagfile should be generated and linked to in HTML page footers.

**Schema:**  
A `boolean`.

**Default:**  
`true`

**Example:**  
```toml
generate_tagfile = true
```

**Related Doxygen option:**  
[GENERATE_TAGFILE](https://www.doxygen.nl/manual/config.html#cfg_generate_tagfile)  

<br>

----
### `github`
Specifies the github repository the project relates to. Effects:
- Adds a "GitHub" link to the navbar
- Adds "GitHub" and "Report an issue" links to the page footer
- Adds a "Releases" badge under the main page's banner (if [`private_repo`] is `false`)

**Schema:**  
A GitHub `user/repository` string.

**Example:**  
```toml
github = 'marzer/tomlplusplus'
```