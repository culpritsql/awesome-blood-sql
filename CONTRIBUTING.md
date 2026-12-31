# Contributing to Awesome Blood SQL

Help readers choose a tool for a specific SQL task. You can [suggest a project](https://github.com/culpritsql/awesome-blood-sql/issues/new?template=project.yml) or open a pull request directly. Maintainers are welcome to submit their own work. Tell us how you are involved.

## What belongs here

- A public Blood implementation with a clear SQL use case. This includes drivers, engines, adapters, query builders, migrations, code generators, test tools and wire formats. A larger project can qualify through a dedicated Blood package.
- A README or guide with enough setup information to try it. Identify a Blood version in the documentation, a manifest or a build configuration.
- A working example or test in the source that demonstrates the behavior described. Pin the link to a specific commit. Use a disposable database for examples that change data.
- A clear account of runtime dependencies and limitations. Mention native libraries, external workers, OS requirements, server versions or patches when they affect the choice.
- A distinct reason to use the project. Competing implementations are welcome. Explain the difference for a fork or a second package from the same repository.

A preview or experiment can qualify. We have no star, age or sponsorship requirements. We leave out placeholders, promotional pages and applications whose only connection to the topic is storing data in a database.

## Submit a change

1. Search the [list](README.md) for the name and repository. Update an existing entry when the project has moved or changed.
2. Choose the most useful section. For a new category, add a matching navigation link. Keep a submission focused on one project or correction.
3. Link the project name to its public repository or package directory. The Blood version should link to the reviewed revision. The example should link to a concrete test or example at the **same commit**. On GitHub, press `y` while viewing a file to make its URL permanent.
4. Describe what a user can do in one short sentence. Put the key runtime requirement underneath it. Prefer specifics such as a dialect, feature or deployment constraint over comparisons.
5. Check the rendered Markdown and links. In the PR, give the license or say if you found none. Tell us what you read, what you ran, the environment and any steps you skipped. A source review is fine. Never include credentials, private endpoints or production data.

### Row format

Copy a row from the relevant section or use this pattern. Replace the uppercase placeholders.

```markdown
| **[NAME](PROJECT_URL)**<br><sub>Blood [VERSION](REVISION_URL)</sub> | TASK<br><sub>REQUIREMENTS</sub> | [EXAMPLE](PERMALINK) |
```

## How we review

Reviewers open the source, setup instructions and pinned example, then check whether the summary and dependencies match them. A codec needs a clear transport boundary. An adapter needs an identified driver or engine. Flag a missing license so readers know to ask about reuse.

Describe benchmarks only with a reproducible workload and a link to the measurements. For formal verification, link to the precise claim, inputs and assumptions. Distinguish tests, bounded models and proofs. Avoid blanket claims about performance, security or production readiness.

We apply the same criteria to projects maintained by Culprit SQL. Entries are unranked. We may ask for clarification, update a stale entry or remove a project whose source or example is no longer available.

## Corrections

For a broken link, incompatible version, missing dependency or license change, open a small PR or [file an issue](https://github.com/culpritsql/awesome-blood-sql/issues/new). Include the affected entry and a public source for the correction. Report sensitive problems privately to the project's maintainers.

Contributions to this guide are covered by its [MIT license](LICENSE). Linked projects retain their own licenses.
