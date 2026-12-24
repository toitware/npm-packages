# Changelog

## 0.4.4

- Update the syntax coloring for Toit: statements at the top level, map accesses
  in strings, and `abstract mixin` aren't shown as errors anymore.

## 0.4.0

- Switch to @mui v5
- Use `codemirror-theme-vars` in order to use CSS vars to switch between dark
  and light mode.

## 0.3.0

- Fix handling of member access (`o.foo`) which was reported as error.

## 0.2.0

- If toit code is indented by two spaces, assume it is inside a top-level
  function.
- Don't strip whitespace in Toit code snippets.

## 0.1.2

- Add toit syntax coloring support for slice syntax and byte array syntax.
- Fix syntax coloring of escapes in string literals.

## 0.1.1

- Switch to the default theme to prevent legibility issues. We'll probably want
  to switch to another one later, but for now this is a safe bet.

## 0.1.0

- Switch to the `use-codemirror` package for SSR support.

## 0.0.1

- Copied the `CodeBlock` that was in the libs documentation.
- Add a `removeExcessWhitespace` function to make it easier to work with mdx
  files.

### Bug Fixes

- None

### Breaking changes

- None
