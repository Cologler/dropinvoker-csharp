# AGENTS.md

Treat these as personal preferences adapted to this project. Follow the user's
current instructions, respect applicable project configuration, and preserve
existing API contracts. Apply preferences within the requested scope, avoid
unrelated style changes, and distinguish preference differences from correctness
issues during reviews.

## Project Boundaries

- Use the .NET 11 SDK for `DropInvoker.sln`. The Windows desktop application
  targets `net11.0-windows`. Keep WPF views, drag-and-drop handling, scene
  selection and local configuration paths in `DropInvoker`.
- Keep the three `net11.0` libraries independent of WPF. Put shared command
  and runner contracts in `RLauncher` and format-specific loaders in
  `RLauncher.Json` and `RLauncher.Yaml`. Wire these services in `App.OnStartup`.
- Do not execute project code without explicit user instructions. A drop
  can launch an external process specified by local configuration.

## Architecture Notes

- **Ownership and location:** `.agents/ARCHITECTURE.md` is owned and maintained
  solely by coding agents; humans do not manually maintain it. As a codebase
  grows, agents may split details into `.agents/architecture/` while keeping
  `.agents/ARCHITECTURE.md` as the entry point.
- **Content:** Record the codebase map (entry points, module responsibilities,
  and key flows), architectural boundaries and invariants, and design rationale
  explaining why decisions were made rather than restating what the code already
  shows.
- **Maintenance:** Read `.agents/ARCHITECTURE.md` when orienting in the
  repository, and freely create, update, reorganize, or prune it as the codebase
  evolves. Update or remove stale entries when structure, invariants, or design
  decisions change so it reflects the current codebase.
- **Version control:** Commit `.agents/ARCHITECTURE.md` (and any files under
  `.agents/architecture/`) to the repository so it is versioned and shared
  across sessions; do not add it to `.gitignore`.

## .NET Tooling

- **Dependencies:** Use the .NET CLI to add, update, or remove dependencies
  rather than editing project configuration files directly.

## C# Preferences

- **File organization:** Place each top-level type (`class`, `record`, `struct`,
  `interface`, or `enum`) in a separate `.cs` file named after the type; `partial`
  types may span multiple files.
- **Style:** Follow the root `.editorconfig` for naming and formatting.
  Indent with spaces. Preserve names required by source generators and APIs.
- **Formatting:** Separate type members with a blank line, both between
  different member kinds and between members of the same kind (such as
  properties, events, and methods), except between consecutive fields.
- **Local variables and collections:** Prefer collection expressions when the
  language version and target type support them. Prefer `var` for local
  variables, with an explicit type when the initializer is a collection expression.
- **Method organization:** Prefer inline code or a local function for logic used
  only within one method; local functions can share repeated logic within that
  method. Prefer class-level private helpers when reuse across members or
  non-local requirements justify them, including API or delegate contracts and
  required source-generator or framework hooks. Making a method shorter alone
  does not justify extracting a helper.
- **Documentation:** Write comments and documentation in English. Explain design
  decisions instead of restating behavior. Explain workarounds with their reason,
  such as a related issue or what would fail without the workaround. Capitalize
  requirement terms such as `MUST`, `ONLY`, `NOT`, and `NEVER` in code documentation
  and comments when they express actual constraints; retain ordinary casing in
  explanatory prose.
- **Compiler warnings:** Ensure code you edit has no compiler warnings of any
  level. Obtain explicit user approval before suppressing any warning or
  diagnostic message.

### Async

- Preserve interface and override signatures.
- Do not create async wrappers for synchronous methods; let callers invoke them
  explicitly with `Task.Run`.
- Default new async signatures to `Task` or `Task<T>`; avoid non-generic
  `ValueTask` unless an existing contract or demonstrated performance benefit
  justifies it. Prefer `Task` or `Task<T>` for public async APIs so callers need
  not understand `ValueTask` usage constraints.
- Consider `ValueTask<T>` for assembly-internal methods with a built-in result
  cache only when synchronous hits are frequent, callers normally await each
  result directly once, and performance evidence justifies the allocation
  tradeoff. A cache alone is insufficient; account for task composition and
  repeated awaits.
- Use explicit `CancellationToken.None` instead of `default` when passing or
  assigning a non-cancelable token so IDE Find All References can locate
  references to the `None` property.

## WPF and XAML

- Prefer MVVM over direct UI manipulation.
- When creating or changing a Window, UserControl or Page with expected view
  model types, subscribe to DataContextChanged outside design mode only.
  Register as early as possible, before InitializeComponent() and any
  DataContext assignment, to check values set during initialization.
  Use Debug.Assert in the handler to accept null during initialization or
  teardown and instances of any supported view model type. For MainWindow,
  use `Debug.Assert(e.NewValue is null or MainViewModel)`. Binding errors
  alone cannot enforce this contract. Leave unrelated views untouched.
- After editing XAML, automatically format only the edited files with the
  global xstyler CLI. From the solution root, run the following command for
  each edited file, substituting its path for the example file if needed.

  ```powershell
  xstyler -f "DropInvoker/MainWindow.xaml" -c "DropInvoker/Settings.XamlStyler"
  ```

## Delivery Standards

- **No local machine information in commits:** Do not include local
  machine-specific information, such as the project's absolute path on the
  development machine, in repository commits.
- **No Git line-ending warnings:** Ensure Git produces no line-ending warnings,
  such as `LF will be replaced by CRLF` or `CRLF will be replaced by LF`.
- **Code formatting:** Format edited `.cs` files with `dotnet format` before
  delivering changes (for example,
  `dotnet format DropInvoker.sln --severity info --include DropInvoker/MainViewModel.cs`
  when only that file changed, so whitespace, naming,
  and `suggestion`-level `.editorconfig` rules are applied). Keep formatting
  scoped to the files edited in the current task rather than reformatting
  unrelated files.
