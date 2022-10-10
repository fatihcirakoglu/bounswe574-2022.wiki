## Commit Policy

In order to maintain a self-explanatory commit history, several commit message rules must be followed.

- Committer must include a commit message body. Committer must avoid usage of "git commit -m".

- Commit messages must follow the structure below.

```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
```

- Only the scope section (with wrapping parentheses) is optional, and can be omitted according to constraints.

- There must be a blank line between subject and body of the commit message.

- First line of the message (that contains type, scope and subject) must be shorter than 50 characters.

- Other lines of the message must be shorter than 72 characters.

### Commit Type

Commit type is **mandatory** and can be one of the following keywords.

- **feat:** A new feature, relevant to an end user

  User gets a visible benefit from it.

- **fix:** A bugfix, relevant or reported by an end user

  Fixes a problem already reported by the user or that might be reported in the future.

- **docs:** Documantation only changes, independent of end user relevance

- **style:** Changes that do not affect the meaning of the code

  Only cosmetic changes, e.g. remove whitespaces.

- **refactor:** A code change that neither fixes a bug or adds a feature, not directly noticable by an end user

- **perf:** A code change that improves performance

- **test:** A code change that handles testing code and tools

- **chore:** Changes to the build process or auxiliary tools and libraries such as documentation generation, not relevant to the end user

### Commit Scope

Commit scope is **optional** and indicates the location/component of the change. Commit scope can change from one repository to other. The scope **must** be wrapped with parentheses if it is present.

### Commit Subject

Commit subject is **mandatory** and must follow several rules stated below.

- Subject must not end with a dot.

- Subject must be imperative.

```
Use introduce instead of introduced or introducing.
Use remove instead of removed or removing.
```

- Subject must be written with small characters (except abbreviations and special names).

### Commit Body

Commit body is **mandatory** and must follow several rules stated below.

- Each line in commit body must be shorter than 72 characters.
- Body must explain the commit.