# Enhanced GitHub

Enhanced GitHub is a browser extension for GitHub features that [Refined GitHub](https://github.com/refined-github/refined-github) has chosen not to include.

We love Refined GitHub and the work its maintainers do to make GitHub better. We hope that some of these ideas might eventually find their way into Refined GitHub, just as Refined GitHub hopes its improvements will inspire GitHub itself.

## CODEOWNERS approval details

The pull request sidebar shows the minimum combinations of CODEOWNERS approvals that cover the changed files. Expand an owner group to see the matching CODEOWNERS patterns, then expand a pattern to see the changed files it covers.

- [](# "codeowners-reviewers") Shows minimum approval combinations and the matched CODEOWNERS patterns for changed files. ![A single team covers all CODEOWNERS rules](media/codeowners-reviewers.png)

![Alternative teams can satisfy CODEOWNERS coverage](media/codeowners-alternatives.png)

These screenshots show examples of the approval summary. Checkmarks reflect approvals shown in GitHub's Reviewers section. This feature calculates CODEOWNERS coverage only; GitHub's merge box remains authoritative for all merge requirements.

## Development install

1. Run `npm ci` and `npm run build`.
2. In Chromium, open `chrome://extensions`, enable Developer mode, and load the `distribution` directory as an unpacked extension.
3. For Safari, run `npm run build` and open the Safari Xcode project at `safari/Refined GitHub.xcodeproj`.

The source is adapted from [Refined GitHub](https://github.com/refined-github/refined-github) and retains its MIT license and attribution.

## Roadmap considerations

- Revisit token support before adding API-backed features: determine whether fine-grained personal access tokens can meet the required permissions and repository coverage.
