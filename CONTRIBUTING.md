Hi, contributors!
Here you can find everything you need to know about contributing to **Solas**.

# What to contribute (via Pull Requests)

- Bug fixes
- Minor features
- Optimizations
- Documentation updates and translations

# What to report (via Issues)

- Critical bugs
- Major feature requests

Before opening an issue, please **search existing open issues** to avoid duplicates.

# How to contribute

1. Fork the repository
2. Clone your fork locally
3. Check your .NET version:
```
   dotnet --list-sdks
```
   You need at least .NET 10. If you don't have it, please install the latest version.
4. Make your changes, commit, and push them to your fork
5. Open a pull request using one of the following prefixes in the title:
   - `fix:` – bug fixes
   - `feat:` – new features
   - `opt:` – optimizations
   - `docs:` – documentation

Please keep each pull request focused on a **single change**.

# Code Style

- Follow standard C# naming conventions (`PascalCase` for public members/types, `camelCase` for local variables and parameters).
- Avoid excessive comments – add them only where needed to explain non-obvious logic or math.
- Whenever possible, use objects allocated on the stack instead of objects on the heap.

# No AI Contributions 

We **do not accept unreviewed AI-generated pull requests**. Using AI tools during development is fine, provided that you thoroughly review and understand your code before submitting a PR, and submit it from your own personal account rather than an automated agent.

# Questions & License

- Have a question? Start a thread in GitHub Discussions instead of opening a bug issue.
- By contributing to Solas, you agree that your contributions will be licensed under the project's **LICENSE**.