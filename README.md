# org-context-extended

Helper functions for detecting Org mode context and flexible word counting in Org buffers.

## Overview

This package provides a collection of helper functions for detecting various Org mode contexts at point, plus a flexible word counting function that uses these helpers. These functions are useful for word counting, navigation, and other operations that need to understand the context of the current position in an Org mode buffer.

## Features

- **Context Detection**: Helper functions to detect if point is in:
  - Commented lines
  - Drawers
  - Headings
  - Properties
  - Tables
  - Blocks (SRC, EXAMPLE, QUOTE, etc.)
  - Content under headings with specific tags

- **Flexible Word Counting**: Count words with fine-grained control over what to include or exclude based on context

## Installation

### Manual Installation

1. Download `org-context-extended.el`
2. Place it in your Emacs load path
3. Add to your Emacs configuration:

```elisp
(require 'org-context-extended)
```

## Usage

### Interactive Word Counting

The simplest way to use this package is to run the word counting function interactively:

```
M-x org-context-count-words
```

When called interactively, it will:
- Count words in the active region if one is selected, or the whole buffer otherwise
- Apply sensible defaults: ignore comments, drawers, headings, properties, tables, blocks, and content under headings tagged with "noexport"

### Programmatic Word Counting

For more control, call the function programmatically with boolean arguments:

```elisp
;; Count everything (no filtering)
(org-context-count-words nil nil nil nil nil nil nil nil nil)

;; Ignore only comments and drawers
(org-context-count-words nil nil t t nil nil nil nil nil)

;; Ignore all contexts and content under "noexport" and "draft" tags
(org-context-count-words nil nil t t t t t t '("noexport" "draft"))

;; Count words in a specific region, ignoring tables and blocks
(org-context-count-words (point-min) (point-max) nil nil nil nil t t nil)
```

### Function Arguments

`org-context-count-words` accepts the following arguments:

- `BEGIN` and `END`: Region to count (defaults to region or whole buffer)
- `IGNORE-COMMENTS-P`: Ignore commented lines (lines starting with #)
- `IGNORE-DRAWERS-P`: Ignore drawer content
- `IGNORE-HEADINGS-P`: Ignore heading lines (lines starting with *)
- `IGNORE-PROPERTIES-P`: Ignore property lines
- `IGNORE-TABLES-P`: Ignore Org mode table lines
- `IGNORE-BLOCKS-P`: Ignore content inside #+BEGIN...#+END blocks
- `TAGS-TO-IGNORE`: List of tag strings. Content under headings with these tags will be excluded

### Using Context Detection Helpers

You can also use the context detection helpers independently:

```elisp
;; Check if point is in a table
(when (org-context-in-table-p)
  (message "You are in a table"))

;; Check if point is inside a code block
(when (org-context-in-block-p)
  (message "You are in a block"))

;; Check if point is under a heading with "noexport" tag
(when (org-context-under-heading-with-tag-p '("noexport"))
  (message "This content won't be exported"))
```

## Customization

### Custom Ignore Tags

You can customize which tags trigger content exclusion:

```elisp
(setq org-context-ignore-tags '("noexport" "ignore" "draft" "nowc"))
```

This affects the default behavior when `org-context-count-words` is called interactively or when the `tags-to-ignore` argument is not explicitly provided.

## Requirements

- Emacs 24 or later
- cl-lib 0.5 or later
- org-mode (included with Emacs)

## License

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

## Author

jcastp

Created: 2025-11-06
