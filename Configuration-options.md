- [aliases]
- [author]
- [autolinks]
- [badges]
- [changelog]
- [code_blocks]
    + [code_blocks.enums]
    + [code_blocks.macros]
    + [code_blocks.namespaces]
    + [code_blocks.numeric_literals]
    + [code_blocks.string_literals]
    + [code_blocks.types]
- [cpp]
- [description]
- [examples]
    + [examples.paths]
    + [examples.recursive_paths]
    + [examples.patterns]
- [extra_files]
- [favicon]
- [generate_tagfile]
- [github]
- [html_header]
- [images]
    + [images.paths]
    + [images.recursive_paths]
- [implementation_headers]
- [inline_namespaces]
- [internal_docs]
- [jquery]
- [license]
- [logo]
- [macros]
- [meta_tags]
- [name]
- [navbar]
- [private_repo]
- [robots]
- [scripts]
- [show_includes]
- [sources]
    + [sources.extract_all]
    + [sources.paths]
    + [sources.recursive_paths]
    + [sources.patterns]
    + [sources.strip_paths]
    + [sources.strip_includes]
- [stylesheets]
- [tagfiles]
- [theme]
- [warnings]
    + [warnings.enabled]
    + [warnings.treat_as_errors]
    + [warnings.undocumented]

<br> <!-- ========================================================================================================== -->

## `aliases`
Doxygen `@command` aliases.  

#### Schema:
A table containing `alias` &rArr; `substitution` mappings.

#### Example:
```toml
[aliases]
'make_link{1}' = '<a href="\1">\1</a>'
'make_link{2}' = '<a href="\1">\2</a>'
```

#### Related Doxygen options:
[ALIASES]

<br><br> <!-- ====================================================================================================== -->

## `author`
The author of the project.

#### Schema:
A `string`.

#### Example:
```toml
author = 'Mark Gillard'
```

<br><br> <!-- ====================================================================================================== -->

## `autolinks`
Adds additional automatic hotlinking beyond what Doxygen and tagfiles can provide alone.

#### Schema:
A table containing `regex` &rArr; `uri` mappings. `uri` can be local or a fully-qualified external link.

#### Example:
```toml
[autolinks]
'(?:toml::)?parse[_ ]results?' = 'classtoml_1_1parse__result.html'
'(?:toml::)?parse[_ ]errors?'  = 'classtoml_1_1parse__error.html'
'(?:toml::)?node[_ ]views?'    = 'classtoml_1_1node__view.html'
```

<br><br> <!-- ====================================================================================================== -->

## `badges`
Adds shields.io-style badges under your main page's banner image.

#### Schema:
A table containing `description` &rArr; `[ image, uri ]` mappings. `image` can be local or a fully-qualified external link.

#### Example:
```toml
[badges]
'C++20'       = [ 'badge-C++20.svg', 'https://en.cppreference.com/w/cpp/compiler_support' ]
'TOML v1.0.0' = [ 'badge-TOML.svg', 'https://toml.io/en/v1.0.0' ]
```

<br><br> <!-- ====================================================================================================== -->

## `changelog`
Adds a changelog page and a link to it in the site footer.

#### Schema:
A `boolean` or explicit `string` path to the changelog markdown file.

#### Default:
`false`

#### Example:
```toml
changelog = false # no changelog will be generated
changelog = true # find the changelog file in the poxy.toml directory or a parent
changelog = 'path/to/the/changelog.md'
```

#### ℹ&#xFE0F; Notes:
When setting this value to `true`, the library will search for the following filenames, in order:
  - `CHANGELOG.md`
  - `CHANGELOG.txt`
  - `CHANGELOG`
  - `HISTORY.md`
  - `HISTORY.txt`
  - `HISTORY`

Searching starts in the same directory as `poxy.toml`, and continues up through parent directories until a match is found.

Note that the file is assumed to be plain-text and will be parsed as markdown. No other formats are supported.

<br><br> <!-- ====================================================================================================== -->

## `code_blocks`
A table of nested options for improving how `<code>` blocks are rendered as HTML. See the specific entries below.

<br><br> <!-- ====================================================================================================== -->

## `code_blocks.enums`
Injects additional enum values into the syntax highligher.

#### Schema:
A single `regex` or an array of `regexes`.  

#### Example:
```cpp
namespace magic
{
    enum class values
    {
        a,
        b,
        c,
        COUNT
    };
}
```
```toml
[code_blocks]
enums = [ 'magic::values::[a-zA-Z]+' ]
```

#### ℹ&#xFE0F; Notes:
You do not need to add enum values from your own code or from the C++ standard library; Poxy does this for you.

<br><br> <!-- ====================================================================================================== -->

## `code_blocks.macros`
Injects additional preprocessor macro `#defines` into the syntax highlighter.

#### Schema:
A single `regex` or an array of `regexes`.  

#### Example:
```toml
[code_blocks]
macros = [ 'TOML_[A-Z0-9_]+?', 'print_value' ]
```

#### ℹ&#xFE0F; Notes:
You generally do not need to add macros from your own code or [C++ feature test macros] since Poxy does this for
you. That being said, given library-specific macros tend to be 'namespaced' using a common prefix, a catch-all regex
can be a useful future-proofing mechanism.

<br><br> <!-- ====================================================================================================== -->

## `code_blocks.namespaces`
Injects additional namespaces into the syntax highlighter.

#### Schema:
A single `regex` or an array of `regexes`.  

#### Example:
```cpp
namespace magic
{
    namespace more_magic { /* ... */ }
}
```
```toml
[code_blocks]
namespaces = [ 'magic(::more_magic)?' ]
```

#### ℹ&#xFE0F; Notes:
You do not need to add namespaces from your own code or from the C++ standard library; Poxy does this for you.

<br><br> <!-- ====================================================================================================== -->

## `code_blocks.numeric_literals`
Injects additional numeric literal operators into the syntax highlighter.

#### Schema:
A single `regex` or an array of `regexes`.  

#### Example:
```cpp
constexpr uint64_t operator"" _u64 (unsigned long long n) noexcept
{
    return static_cast<uint64_t>(n);
}
```
```toml
[code_blocks]
numeric_literals = [ '_u64' ]
```

<br><br> <!-- ====================================================================================================== -->

## `code_blocks.string_literals`
Injects additional string literal operators into the syntax highlighter.

#### Schema:
A single `regex` or an array of `regexes`.  

#### Example:
```cpp
void operator"" _print(const char* str)
{
    std::cout << str << '\n';
}
```
```toml
[code_blocks]
string_literals = [ '_print' ]
```

<br><br> <!-- ====================================================================================================== -->

## `code_blocks.types`
Injects additional typenames into the syntax highlighter.

#### Schema:
A single `regex` or an array of `regexes`.  

#### Example:
```toml
[code_blocks]
types = [ 'my::namespace::(foo|bar)' ]
```

#### ℹ&#xFE0F; Notes:
You do not need to add typenames from your own code or from the C++ standard library; Poxy does this for you.

<br><br> <!-- ====================================================================================================== -->

## `cpp`
Specifies the minimum C++ version your project targets. Effects:
- Adds a badge under your main page's banner image
- Dictates which [C++ feature test macros] are fed to Doxygen's preprocessor

#### Schema:
A `string` or `integer` containing the C++ standard year as YYYY or YY, e.g. `2003`, `17`, `'20'`, etc.

#### Default:
The current three-yearly C++ standard as if by `(current year - 2)`.

#### Example:
```toml
cpp = 17
```

<br><br> <!-- ====================================================================================================== -->

## `description`
A brief description of the project.

#### Schema:
A `string`.

#### Example:
```toml
description = 'TOML for modern C++'
```

#### ℹ&#xFE0F; Notes:
Poxy will attempt to derive the value from `PROJECT_BRIEF` in neighbouring `Doxyfile` or `Doxyfile-mcss` files if this
property is not explicitly specified in `poxy.toml`.

#### Related Doxygen options:
[PROJECT_BRIEF]

<br><br> <!-- ====================================================================================================== -->

## `examples`
A table of nested options relating to Doxygen's discovery of example code for `@include`, `@snippet`, et cetera. See the specific entries below.

<br><br> <!-- ====================================================================================================== -->

## `examples.paths`
## `examples.recursive_paths`
## `examples.patterns`

Specifies the input paths and file path filter patterns used by Doxygen to discover example code specified using
`@include`, `@snippet`, etc. Directories specified using `recursive_paths` are searched recursively, while those
specified using `paths` are only subject to shallow searches.

#### Schema:
A single `string` or an array of `strings`.  

#### Default:
- `paths` and `recursive_paths`: No paths are specified by default.
- `patterns`: `*` (all files are matched)

#### Example:
```toml
[examples]
paths           = '../examples'
recursive_paths = [ '../../include', '../../src' ]
patterns        = [ '*.h' , '*.cpp' ]
```

#### ℹ&#xFE0F; Notes:
Poxy will merge these paths with those specified as `EXAMPLE_PATH` in neighbouring `Doxyfile` or `Doxyfile-mcss` files.

#### Related Doxygen options:
[EXAMPLE_PATH]  
[EXAMPLE_RECURSIVE]  
[EXAMPLE_PATTERNS]  

<br><br> <!-- ====================================================================================================== -->

## `extra_files`
A list of local files to copy verbatim to the output `html` directory.

#### Schema:
A single `string` or an array of `strings`.  

#### Example:
```toml
extra_files = [
    'images/banner_small.png',
    'images/badge-awesome.svg',
    'images/badge-TOML.svg',
    'images/badge-C++20.svg'
]
```

#### Related Doxygen options:
[HTML_EXTRA_FILES]

<br><br> <!-- ====================================================================================================== -->

## `favicon`
Path to the icon file to use as the HTML site's favicon.

#### Schema:
A `string`.

#### Example:
```toml
favicon = 'images/favicon.ico'
```

#### Related m.css option:
[M_FAVICON]

<br><br> <!-- ====================================================================================================== -->

## `generate_tagfile`
Specifies whether a doxygen tagfile should be generated and linked to in HTML page footers.

#### Schema:
A `boolean`.

#### Default:
`true`

#### Example:
```toml
generate_tagfile = true
```

#### Related Doxygen options:
[GENERATE_TAGFILE]

<br><br> <!-- ====================================================================================================== -->

## `github`
Specifies the github repository the project relates to. Effects:
- Adds a "GitHub" link to the navbar
- Adds "GitHub" and "Report an issue" links to the page footer
- Adds a "Releases" badge under the main page's banner (if [`private_repo`] is `false`)
- Generates Github issue links (`#999`) in the changelog page when [`changelog`] is used
- Generates Github username links (`@person`) in the changelog page  when [`changelog`] is used

#### Schema:
A GitHub `user/repository` string.

#### Example:
```toml
github = 'marzer/tomlplusplus'
```

<br><br> <!-- ====================================================================================================== -->

## `html_header`
Adds an additional snippet of HTML to each page's `<head>` section.

#### Schema:
A single `string`.

#### Example:
```toml
html_header = '''
    <script> console.log("this is going to be ugly!"); </script>
    <style> div { background-color: red; } </style>
''''
```

#### ℹ&#xFE0F; Notes:
This option is exposed for more advanced scenarios since most things you'd typically put in a page's `<head>`
already have their own configuration options:
- Setting page title: [`name`]
- Adding CSS stylesheets: [`stylesheets`]
- Adding JS scripts: [`scripts`]
- Adding page metadata (`<meta>`tags): [`meta_tags`]
- Controlling robots/scrapers: [`robots`]

#### Related m.css options:
[HTML_HEADER]

<br><br> <!-- ====================================================================================================== -->

## `images`
A table of nested options relating to Doxygen's discovery of image files for the `@image` command.
See the specific entries below.

<br><br> <!-- ====================================================================================================== -->

## `images.paths`
## `images.recursive_paths`
Specifies the input paths used by Doxygen to discover images specified using the `@image` command.
Directories specified using `recursive_paths` are searched recursively, while those specified using `paths`
are only subject to shallow searches.

#### Schema:
A single `string` or an array of `strings`.  

#### Example:
```toml
[images]
paths           = '../images'
# recursive_paths = [ ]
```

#### ℹ&#xFE0F; Notes:
Poxy will merge these paths with those specified as `IMAGE_PATH` in neighbouring `Doxyfile` or `Doxyfile-mcss` files.

#### Related Doxygen options:
[IMAGE_PATH]

<br><br> <!-- ====================================================================================================== -->

## `implementation_headers`
Folds documentation from internal implementation headers up into the public header they support.

#### Schema:
A table containing `header` &rArr; `impl header` mappings.

#### Example:
Given a project with the following structure:
```
/include
    /impl
        strings_utf8.h
        strings_utf16.h
        strings_utf32.h
    strings.h
```
To have all documentation parsed from the `/impl/strings_XXXX.h` headers appear as though it were
actually from `strings.h`:
```toml
[implementation_headers]
'include/strings.h' = [
    'include/impl/strings_utf8.h',
    'include/impl/strings_utf16.h',
    'include/impl/strings_utf32.h'
]
```

<br><br> <!-- ====================================================================================================== -->

## `inline_namespaces`
Tells Doxygen which namespaces are `inline namespaces`, since older versions of Doxygen would lose this information.

#### Schema:
A single `string` or an array of `strings`.  

#### Example:
```toml
inline_namespaces = [ 'toml::literals' ]
```

#### ℹ&#xFE0F; Notes:
This property is unnecessary if you're using Doxygen 1.8.19 or later.

<br><br> <!-- ====================================================================================================== -->

## `internal_docs`
Specifies that the documentation generated from this config file is 'internal'. Effects:
- `true`:
    - Sets Doxygen's [INTERNAL_DOCS] to `YES`
    - Adds `private` and `internal` to Doxygen's [ENABLED_SECTIONS]
- `false`:
    - Sets Doxygen's [INTERNAL_DOCS] to `NO`
    - Adds `public` and `external` to Doxygen's [ENABLED_SECTIONS]

#### Schema:
A `boolean`.

#### Default:
`false`

#### Example:
```toml
internal_docs = false
```

#### Related Doxygen options:
[ENABLED_SECTIONS]  
[INTERNAL_DOCS]

<br><br> <!-- ====================================================================================================== -->

## `jquery`
Specifies whether [jQuery](https://jquery.com/) should be included as part of the generated HTML.

#### Schema:
A `boolean`

#### Default:
`false`

#### Example:
```toml
jquery = true
```

#### ℹ&#xFE0F; Notes:
Poxy itself does not (currently) make use of jQuery; this is provided as a convenience if you wish to make use of it
in additional script files added via [`scripts`]. Setting this to `true` if you do not intend to add any of your own
custom javascript serves no purpose.

<br><br> <!-- ====================================================================================================== -->

## `license`
Specifies the license used by the project. Effects:
- Adds a license link to the HTML page footer
- Adds a badge under your main page's banner image

#### Schema:
An `[ SDPX, uri ]` pair.
`uri` can be local or a fully-qualified external link.

#### Example:
```toml
license = [ 'MIT', 'https://github.com/marzer/tomlplusplus/blob/master/LICENSE' ]
```

<br><br> <!-- ====================================================================================================== -->

## `logo`
Specifies the project logo image to feature in the HTML navbar.

#### Schema:
A `string`.

#### Example:
```toml
logo = 'images/logo.png'
```

#### ℹ&#xFE0F; Notes:
Poxy will attempt to derive the value from `PROJECT_LOGO` in neighbouring `Doxyfile` or `Doxyfile-mcss` files
if this property is not explicitly specified in `poxy.toml`.

#### Related Doxygen options:
[PROJECT_LOGO]

<br><br> <!-- ====================================================================================================== -->

## `macros`
Specifies additional macros to pass to Doxygen's preprocessor. Also makes these definitions known to the syntax highlighter.

#### Schema:
A table containing `macro` &rArr; `expansion` mappings.

#### Example:
```toml
[macros]
'TOML_ASYMMETRICAL_EQUALITY_OPS(...)' = 'static_assert(true)'
'TOML_ABI_NAMESPACE_START(...)'       = 'static_assert(true)'
'TOML_ABI_NAMESPACE_BOOL(...)'        = 'static_assert(true)'
```

#### ℹ&#xFE0F; Notes:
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

Poxy will also use any `PREDEFINED` values it finds in neighbouring `Doxyfile` or `Doxyfile-mcss` files.

#### Related Doxygen options:
[PREDEFINED]

<br><br> <!-- ====================================================================================================== -->

## `meta_tags`
Specifies addititional `<meta>` tags to add to the generated HTML `<head>`.

#### Schema:
A table of `name` &rArr; `content` mappings, where `content` may be a `string` or an `integer`.

#### Example:
```toml
[meta_tags]
'google-site-verification' = 'kjnwnkj234njk324wefknsdf'
```

<br><br> <!-- ====================================================================================================== -->

## `name`
The name of the project.

#### Schema:
A `string`.

#### Example:
```toml
name = 'toml++'
```

#### ℹ&#xFE0F; Notes:
Poxy will attempt to derive the value from `PROJECT_NAME` in neighbouring `Doxyfile` or `Doxyfile-mcss` files
if this property is not explicitly specified in `poxy.toml`.

#### Related Doxygen options:
[PROJECT_NAME]

<br><br> <!-- ====================================================================================================== -->

## `navbar`
Specifies what appears on the navbar of each HTML page.

#### Schema:
A single `string` or list of `strings`:
| Value | Links to |
|-|-|
| `annotated` | Same as `classes` |
| `classes` | Project class and struct index page |
| `files` | Project file hierarchy index page (per Doxygen's `@file` command ) |
| `github` | Project github repository (per config option [`github`]). |
| `groups` | Index of function and type groups created using `@addgroup`, `@ingroup`, etc. |
| `modules` | Same as `groups` |
| `namespaces` | Project namespace index page |
| `pages` | Index of articles created using `@mainpage`, `@page`, etc. |
| `<a href=""></a>` | Custom anchor tags can be added directly. |

#### Default:
`files`, `groups`, `namespaces`, `classes` and `github` (if a repository is specified).

#### Example
```toml
navbar = [ 'namespaces', 'classes' ]
```

#### ℹ&#xFE0F; Notes:
The `github` link is always added if a repository is specified, though you can explicitly specify it yourself
if you wish to change its position on the navbar.

#### Related m.css options:
[M_LINKS_NAVBAR1]  
[M_LINKS_NAVBAR2]

<br><br> <!-- ====================================================================================================== -->

## `private_repo`
Specifies whether the Github repository for this project is private.

#### Schema:
A `boolean`.

#### Default:
`false`

#### Example:
```toml
private_repo = false
```

<br><br> <!-- ====================================================================================================== -->

## `robots`
Specifies whether search 'bots' and webcrawlers should interact with the generated HTML.

#### Schema:
A `boolean`.

#### Default:
`true`

#### Example:
```toml
robots = true
```

<br><br> <!-- ====================================================================================================== -->

## `scripts`
A list of javascript files to include as `<script>` tags in the `<head>` of each generated HTML page.

#### Schema:
A single `string` or an array of `strings`.  

#### Example:
```toml
scripts = [
    'some_local_script.js',
    'https://code.jquery.com/jquery-3.6.0.min.js'
]
```

#### ℹ&#xFE0F; Notes:
Any local files will be copied to the output directory as if by adding them to [`extra_files`].

#### Related Doxygen options:
[HTML_EXTRA_FILES]

<br><br> <!-- ====================================================================================================== -->

## `show_includes`
Specifies whether `#include` directives should be shown in HTML pages.

#### Schema:
A `boolean`.

#### Default:
`true`

#### Example:
```toml
show_includes = true
```

<br><br> <!-- ====================================================================================================== -->

## `sources`
A table of nested options relating to Doxygen's discovery and handling of source files. See the specific entries below.

<br><br> <!-- ====================================================================================================== -->

## `sources.extract_all`
Default behaviour is to only emit documentation for explicitly documented symbols to encourage careful, selective
documentation practices. Override this by setting `sources.extract_all` to `true`.

#### Schema:
A `boolean`

#### Default:
`false`

#### Example:
```toml
[sources]
extract_all = true
```

#### Related Doxygen options:
[EXTRACT_ALL]

#### Related m.css options:
[M_SHOW_UNDOCUMENTED]

<br><br> <!-- ====================================================================================================== -->


## `sources.paths`
## `sources.recursive_paths`
## `sources.patterns`

Specifies the input paths and file path filter patterns used by Doxygen to discover documentation source files.
Directories specified using `recursive_paths` are searched recursively, while those specified using `paths`
are only subject to shallow searches.

#### Schema:
A single `string` or an array of `strings`.  

#### Default:
- `paths` and `recursive_paths`: No paths are specified by default.
- `patterns`: `*.h`, `*.hh`, `*.hxx`, `*.hpp`, `*.h++`, `*.inc`, `*.markdown`, `*.md`, `*.dox`

#### Example:
```toml
[sources]
paths           = 'pages'
recursive_paths = [ '../include' ]
patterns        = [ '*.h' , '*.dox' ]
```

#### ℹ&#xFE0F; Notes:
Poxy will merge these paths with those specified as `INPUT` in neighbouring `Doxyfile` or `Doxyfile-mcss` files.

#### Related Doxygen options:
[INPUT]  
[FILE_PATTERNS]  
[RECURSIVE]

<br><br> <!-- ====================================================================================================== -->

## `sources.strip_paths`
Specifies path prefixes to strip from file paths emitted in documentation.

#### Schema:
A single `string` or an array of `strings`.  

#### Example:
```toml
[sources]
strip_paths     = [ '../include' ]
```

#### ℹ&#xFE0F; Notes:
Poxy will merge these values with those specified as `STRIP_FROM_PATH` in neighbouring `Doxyfile` or `Doxyfile-mcss` files.

#### Related Doxygen options:
[STRIP_FROM_PATH]

<br><br> <!-- ====================================================================================================== -->

## `sources.strip_includes`
Specifies path prefixes to strip from `#include <path/to/header.h>` directives emitted in documentation.

#### Schema:
A single `string` or an array of `strings`.  

#### Example:
```toml
[sources]
strip_includes  = 'include/'
```

#### ℹ&#xFE0F; Notes:
This property is applied _after_ [`sources.strip_paths`]; the final rendered version of `#include` directives is a
combination of both options.

#### Related Doxygen options:
[STRIP_FROM_INC_PATH]

<br><br> <!-- ====================================================================================================== -->

## `stylesheets`
A list of CSS files to include as `<link>` tags in the `<head>` of each generated HTML page.

#### Schema:
A single `string` or an array of `strings`.  

#### Example:
```toml
stylesheets = [
    'my_fancy_styles.css',
    'https://fonts.googleapis.com/css?family=Source+Sans+Pro:400,400i,600,600i%7CSource+Code+Pro:400,400i,600'
]
```

#### ℹ&#xFE0F; Notes:
Any local files will be copied to the output directory as if by adding them to [`extra_files`].

#### Related Doxygen options:
[HTML_EXTRA_STYLESHEET]

<br><br> <!-- ====================================================================================================== -->

## `tagfiles`
Specifies additional tagfiles for Doxygen to use during documentation generation.

#### Schema:
A table of `tagfile` &rArr; `base_uri` mappings. `tagfile` can be local or a fully-qualified external link
to a web resource (in which case it is downloaded and cached locally).

#### Example:
```toml
[tagfiles]
'https://marzer.github.io/tomlplusplus/tomlplusplus.tagfile.xml' = 'https://marzer.github.io/tomlplusplus/'
```

#### ℹ&#xFE0F; Notes:
You don't need to apply the C++ standard library tagfile from cppreference.com; Poxy automatically does this for you.

#### Related Doxygen options:
[TAGFILES]

<br><br> <!-- ====================================================================================================== -->

## `theme`
Specifies the default visual theme to use in the generated HTML pages.

#### Schema:
A `string`. May be one of the following values:
- `light`
- `dark`

#### Default:
`dark`

#### Example:
```toml
theme = 'light'
```

#### ℹ&#xFE0F; Notes:
As of v0.7.0 this option only controls the _default_ theme to use, with there being a navbar button for users to switch
between light and dark as they please.

#### Related m.css options:
[M_THEME_COLOR]

<br><br> <!-- ====================================================================================================== -->

## `warnings`
A table of nested options relating to the handling of warnings. See the specific entries below.

<br><br> <!-- ====================================================================================================== -->

## `warnings.enabled`
Controls the emission of all warnings.

#### Schema:
A `boolean`.

#### Default:
`true`

#### Example:
```toml
[warnings]
enabled = true
```

#### ℹ&#xFE0F; Notes:
Poxy will attempt to derive the value from `WARNINGS` in neighbouring `Doxyfile` or `Doxyfile-mcss` files
if this property is not explicitly specified in `poxy.toml`.

#### Related Doxygen options:
[WARNINGS]

<br><br> <!-- ====================================================================================================== -->

## `warnings.treat_as_errors`
Specifies whether warnings should be treated as errors and cause Poxy to exit with an error code.

#### Schema:
A `boolean`.

#### Default:
`false`

#### Example:
```toml
[warnings]
treat_as_errors = true
```

#### ℹ&#xFE0F; Notes:
Poxy will attempt to derive the value from `WARN_AS_ERROR` in neighbouring `Doxyfile` or `Doxyfile-mcss` files
if this property is not explicitly specified in `poxy.toml`.  

You can also enable this on the command-line using `--werror`.
The command-line option always takes precedence over config files.

#### Related Doxygen options:
[WARN_AS_ERROR]

<br><br> <!-- ====================================================================================================== -->

## `warnings.undocumented`
Specifies if undocumented classes, types, defines etc. should cause Doxygen to emit warnings.

#### Schema:
A `boolean`.

#### Default:
`true`

#### Example:
```toml
[warnings]
undocumented = false
```

#### ℹ&#xFE0F; Notes:
Poxy will attempt to derive the value from `WARN_IF_UNDOCUMENTED` in neighbouring `Doxyfile` or `Doxyfile-mcss` files
if this property is not explicitly specified in `poxy.toml`.  

#### Related Doxygen options:
[WARN_IF_UNDOCUMENTED]

<!-- =============================================================================================================== -->

[C++ feature test macros]: https://en.cppreference.com/w/cpp/feature_test

[`aliases`]: #aliases
[`author`]: #author
[`autolinks`]: #autolinks
[`badges`]: #badges
[`changelog`]: #changelog
[`code_blocks.enums`]: #code_blocksenums
[`code_blocks.macros`]: #code_blocksmacros
[`code_blocks.namespaces`]: #code_blocksnamespaces
[`code_blocks.numeric_literals`]: #code_blocksnumeric_literals
[`code_blocks.string_literals`]: #code_blocksstring_literals
[`code_blocks.types`]: #code_blockstypes
[`code_blocks`]: #code_blocks
[`cpp`]: #cpp
[`defines`]: #macros
[`description`]: #description
[`examples.paths`]: #examplespaths
[`examples.patterns`]: #examplespatterns
[`examples.recursive_paths`]: #examplesrecursive_paths
[`examples`]: #examples
[`extra_files`]: #extra_files
[`favicon`]: #favicon
[`generate_tagfile`]: #generate_tagfile
[`github`]: #github
[`html_header`]: #html_header
[`images.paths`]: #imagespaths
[`images.recursive_paths`]: #imagesrecursive_paths
[`images`]: #images
[`implementation_headers`]: #implementation_headers
[`inline_namespaces`]: #inline_namespaces
[`internal_docs`]: #internal_docs
[`license`]: #license
[`logo`]: #logo
[`jquery`]: #jquery
[`macros`]: #macros
[`meta_tags`]: #meta_tags
[`name`]: #name
[`navbar`]: #navbar
[`private_repo`]: #private_repo
[`robots`]: #robots
[`scripts`]: #scripts
[`show_includes`]: #show_includes
[`sources.extract_all`]: #sourcesextract_all
[`sources.paths`]: #sourcespaths
[`sources.patterns`]: #sourcespatterns
[`sources.recursive_paths`]: #sourcesrecursive_paths
[`sources.strip_includes`]: #sourcesstrip_includes
[`sources.strip_paths`]: #sourcesstrip_paths
[`sources`]: #sources
[`stylesheets`]: #stylesheets
[`tagfiles`]: #tagfiles
[`theme`]: #theme
[`warnings`]: #warnings
[`warnings.enabled`]: #warningsenabled
[`warnings.treat_as_errors`]: #warningstreat_as_errors
[`warnings.undocumented`]: #warningsundocumented

[aliases]: #aliases
[author]: #author
[autolinks]: #autolinks
[badges]: #badges
[changelog]: #changelog
[code_blocks.enums]: #code_blocksenums
[code_blocks.macros]: #code_blocksmacros
[code_blocks.namespaces]: #code_blocksnamespaces
[code_blocks.numeric_literals]: #code_blocksnumeric_literals
[code_blocks.string_literals]: #code_blocksstring_literals
[code_blocks.types]: #code_blockstypes
[code_blocks]: #code_blocks
[cpp]: #cpp
[defines]: #macros
[description]: #description
[examples.paths]: #examplespaths
[examples.patterns]: #examplespatterns
[examples.recursive_paths]: #examplesrecursive_paths
[examples]: #examples
[extra_files]: #extra_files
[favicon]: #favicon
[generate_tagfile]: #generate_tagfile
[github]: #github
[html_header]: #html_header
[images.paths]: #imagespaths
[images.recursive_paths]: #imagesrecursive_paths
[images]: #images
[implementation_headers]: #implementation_headers
[inline_namespaces]: #inline_namespaces
[internal_docs]: #internal_docs
[jquery]: #jquery
[license]: #license
[logo]: #logo
[macros]: #macros
[meta_tags]: #meta_tags
[name]: #name
[navbar]: #navbar
[private_repo]: #private_repo
[robots]: #robots
[scripts]: #scripts
[show_includes]: #show_includes
[sources.extract_all]: #sourcesextract_all
[sources.paths]: #sourcespaths
[sources.patterns]: #sourcespatterns
[sources.recursive_paths]: #sourcesrecursive_paths
[sources.strip_includes]: #sourcesstrip_includes
[sources.strip_paths]: #sourcesstrip_paths
[sources]: #sources
[stylesheets]: #stylesheets
[tagfiles]: #tagfiles
[theme]: #theme
[warnings]: #warnings
[warnings.enabled]: #warningsenabled
[warnings.treat_as_errors]: #warningstreat_as_errors
[warnings.undocumented]: #warningsundocumented


[ALIASES]: https://www.doxygen.nl/manual/config.html#cfg_aliases
[ENABLED_SECTIONS]: https://www.doxygen.nl/manual/config.html#cfg_enabled_sections
[EXAMPLE_PATH]: https://www.doxygen.nl/manual/config.html#cfg_example_path
[EXAMPLE_PATTERNS]: https://www.doxygen.nl/manual/config.html#cfg_example_patterns
[EXAMPLE_RECURSIVE]: https://www.doxygen.nl/manual/config.html#cfg_example_recursive
[EXTRACT_ALL]: https://www.doxygen.nl/manual/config.html#cfg_extract_all
[FILE_PATTERNS]: https://www.doxygen.nl/manual/config.html#cfg_file_patterns
[GENERATE_TAGFILE]: https://www.doxygen.nl/manual/config.html#cfg_generate_tagfile
[HTML_EXTRA_FILES]: https://www.doxygen.nl/manual/config.html#cfg_html_extra_files
[HTML_EXTRA_STYLESHEET]: https://www.doxygen.nl/manual/config.html#cfg_html_extra_stylesheet
[IMAGE_PATH]: https://www.doxygen.nl/manual/config.html#cfg_image_path
[IMAGE_PATH]: https://www.doxygen.nl/manual/config.html#cfg_image_path
[INPUT]: https://www.doxygen.nl/manual/config.html#cfg_input
[INTERNAL_DOCS]: https://www.doxygen.nl/manual/config.html#cfg_internal_docs
[PREDEFINED]: https://www.doxygen.nl/manual/config.html#cfg_predefined
[PROJECT_BRIEF]: https://www.doxygen.nl/manual/config.html#cfg_project_brief
[PROJECT_LOGO]: https://www.doxygen.nl/manual/config.html#cfg_project_logo
[PROJECT_NAME]: https://www.doxygen.nl/manual/config.html#cfg_project_name
[RECURSIVE]: https://www.doxygen.nl/manual/config.html#cfg_recursive
[STRIP_FROM_INC_PATH]: https://www.doxygen.nl/manual/config.html#cfg_strip_from_inc_path
[STRIP_FROM_PATH]: https://www.doxygen.nl/manual/config.html#cfg_strip_from_path
[TAGFILES]: https://www.doxygen.nl/manual/config.html#cfg_tagfiles
[WARN_AS_ERROR]: https://www.doxygen.nl/manual/config.html#cfg_warn_as_error
[WARN_IF_UNDOCUMENTED]: https://www.doxygen.nl/manual/config.html#cfg_warn_if_undocumented
[WARNINGS]: https://www.doxygen.nl/manual/config.html#cfg_warnings

[M_FAVICON]: https://mcss.mosra.cz/documentation/doxygen/#configuration
[M_LINKS_NAVBAR1]: https://mcss.mosra.cz/documentation/doxygen/#navbar-links
[M_LINKS_NAVBAR2]: https://mcss.mosra.cz/documentation/doxygen/#navbar-links
[M_SHOW_UNDOCUMENTED]: https://mcss.mosra.cz/documentation/doxygen/#showing-undocumented-symbols-and-files
[M_THEME_COLOR]: https://mcss.mosra.cz/documentation/doxygen/#theme-selection
