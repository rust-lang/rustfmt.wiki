Unstable options can only be used with the `nightly` channel.

# Stable Options

- max_width
    > Maximum width of each line
- hard_tabs
    > Use tab characters for indentation, spaces for alignment
- tab_spaces
    > Number of spaces per tab
- newline_style
    > Unix or Windows line endings
- use_small_heuristics
    > Whether to use different formatting for items and expressions if they satisfy a heuristic notion of 'small'
- reorder_imports
    > Reorder import and extern crate statements alphabetically
- reorder_modules
    > Reorder module statements alphabetically in group
- remove_nested_parens
    > Remove nested parens
- edition
    > The edition of the parser (RFC 2052)
- merge_derives
    > Merge multiple `#[derive(...)]` into a single one
- use_try_shorthand
    > Replace uses of the try! macro by the ? shorthand
- use_field_init_shorthand
    > Use field initialization shorthand if possible
- force_explicit_abi
    > Always print the abi for extern items

# Unstable Options

- file_lines: https://github.com/rust-lang/rustfmt/issues/3397
    > Lines to format; this is not supported in rustfmt.toml, and can only be specified via the --file-lines option
- verbose: https://github.com/rust-lang/rustfmt/issues/3396
    > How much to information to emit to the user
- ignore: https://github.com/rust-lang/rustfmt/issues/3395
    > Skip formatting the specified files and directories
- report_fixme: https://github.com/rust-lang/rustfmt/issues/3394
    > Report all, none or unnumbered occurrences of FIXME in source file comments
- report_todo: https://github.com/rust-lang/rustfmt/issues/3393
    > Report all, none or unnumbered occurrences of TODO in source file comments
- error_on_unformatted: https://github.com/rust-lang/rustfmt/issues/3392
    > Error if unable to get comments or string literals within max_width, or they are left with trailing whitespaces
- error_on_line_overflow: https://github.com/rust-lang/rustfmt/issues/3391
    > Error if unable to get all lines within max_width
- hide_parse_errors: https://github.com/rust-lang/rustfmt/issues/3390
    > Hide errors from the parser
- skip_children: https://github.com/rust-lang/rustfmt/issues/3389
    > Don't reformat out of line modules
- disable_all_formatting: https://github.com/rust-lang/rustfmt/issues/3388
    > Don't reformat anything
- unstable_features: https://github.com/rust-lang/rustfmt/issues/3387
    > Enables unstable features. Only available on nightly channel
- required_version: https://github.com/rust-lang/rustfmt/issues/3386
    > CARGO_PKG_VERSION
- color: https://github.com/rust-lang/rustfmt/issues/3385
    > What Color option to use when none is supplied: Always, Never, Auto
- condense_wildcard_suffixes: https://github.com/rust-lang/rustfmt/issues/3384
    > Replace strings of _ wildcards by a single .. in tuple patterns
- version: https://github.com/rust-lang/rustfmt/issues/3383
    > Version of formatting rules
- blank_lines_lower_bound: https://github.com/rust-lang/rustfmt/issues/3382
    > Minimum number of blank lines which must be put between items
- blank_lines_upper_bound: https://github.com/rust-lang/rustfmt/issues/3381
    > Maximum number of blank lines which can be put between items
- match_block_trailing_comma: https://github.com/rust-lang/rustfmt/issues/3380
    > Put a trailing comma after a block based match arm (non-block arms are not affected)
- trailing_comma: https://github.com/rust-lang/rustfmt/issues/3379
    > How to handle trailing commas for lists
- trailing_semicolon: https://github.com/rust-lang/rustfmt/issues/3378
    > Add trailing semicolon after break, continue and return
- control_brace_style: https://github.com/rust-lang/rustfmt/issues/3377
    > Brace style for control flow constructs
- brace_style: https://github.com/rust-lang/rustfmt/issues/3376
    > Brace style for items
- fn_args_density: https://github.com/rust-lang/rustfmt/issues/3375
    > Argument density in functions
- force_multiline_blocks: https://github.com/rust-lang/rustfmt/issues/3374
    > Force multiline closure bodies and match arms to be wrapped in a block
- match_arm_blocks: https://github.com/rust-lang/rustfmt/issues/3373
    > Wrap the body of arms in blocks when it does not fit on the same line with the pattern of arms
- enum_discrim_align_threshold: https://github.com/rust-lang/rustfmt/issues/3372
    > Align enum variants discrims, if their diffs fit within threshold
- struct_field_align_threshold: https://github.com/rust-lang/rustfmt/issues/3371
    > Align struct fields if their diffs fits within threshold
- overflow_delimited_expr: https://github.com/rust-lang/rustfmt/issues/3370
    > Allow trailing bracket/brace delimited expressions to overflow
- combine_control_expr: https://github.com/rust-lang/rustfmt/issues/3369
    > Combine control expressions with function calls
- binop_separator: https://github.com/rust-lang/rustfmt/issues/3368
    > Where to put a binary operator when a binary expression goes multiline
- spaces_around_ranges: https://github.com/rust-lang/rustfmt/issues/3367
    > Put spaces around the  .. and ..= range operators
- space_after_colon: https://github.com/rust-lang/rustfmt/issues/3366
    > Leave a space after the colon
- space_before_colon: https://github.com/rust-lang/rustfmt/issues/3365
    > Leave a space before the colon
- type_punctuation_density: https://github.com/rust-lang/rustfmt/issues/3364
    > Determines if '+' or '=' are wrapped in spaces in the punctuation of types
- reorder_impl_items: https://github.com/rust-lang/rustfmt/issues/3363
    > Reorder impl items
- merge_imports: https://github.com/rust-lang/rustfmt/issues/3362
    > Merge imports
- imports_layout: https://github.com/rust-lang/rustfmt/issues/3361
    > Item layout inside a import block
- imports_indent: https://github.com/rust-lang/rustfmt/issues/3360
    > Indent of imports
- where_single_line: https://github.com/rust-lang/rustfmt/issues/3359
    > Force where-clauses to be on a single line
- fn_single_line: https://github.com/rust-lang/rustfmt/issues/3358
    > Put single-expression functions on a single line
- struct_lit_single_line: https://github.com/rust-lang/rustfmt/issues/3357
    > Put small struct literals on a single line
- empty_item_single_line: https://github.com/rust-lang/rustfmt/issues/3356
    > Put empty-body functions and impls on a single line
- format_macro_bodies: https://github.com/rust-lang/rustfmt/issues/3355
    > Format the bodies of macros
- format_macro_matchers: https://github.com/rust-lang/rustfmt/issues/3354
    > Format the metavariable matching patterns in macros
- format_strings: https://github.com/rust-lang/rustfmt/issues/3353
    > Format string literals where necessary
- license_template_path: https://github.com/rust-lang/rustfmt/issues/3352
    > Beginning of file must match license template
- normalize_doc_attributes: https://github.com/rust-lang/rustfmt/issues/3351
    > Normalize doc attributes as doc comments
- normalize_comments: https://github.com/rust-lang/rustfmt/issues/3350
    > Convert /* */ comments to // comments where possible
- comment_width: https://github.com/rust-lang/rustfmt/issues/3349
    > Maximum length of comments. No effect unless wrap_comments = true
- format_doc_comments: https://github.com/rust-lang/rustfmt/issues/3348
    > Format doc comments.
- wrap_comments: https://github.com/rust-lang/rustfmt/issues/3347
    > Break comments to fit on the line
- indent_style: https://github.com/rust-lang/rustfmt/issues/3346
    > How do we indent expressions or items
- inline_attribute_width: https://github.com/rust-lang/rustfmt/issues/3343
    > Write an item and its attribute on the same line if their combined width is below a threshold