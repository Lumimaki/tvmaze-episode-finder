# TVmaze Episode Finder publication audit

## Initial audit

The initial audit was a read-only review of the project files, Git status, the tracked file list, and available local Git history. It checked for credentials and sensitive data, files that should be excluded, ignore rules, dependencies and setup requirements, and coverage of the university submission requirements in the README. The website was not run as part of the audit.

- The working tree was clean and contained four tracked files. The review found no obvious credentials in the project files or historical file contents. All four commits on `main` contained author and committer email addresses outside GitHub's `noreply` domain.
- There was no `.gitignore`. The review found no local configuration, caches, dependency directories, or generated files that needed removal. The static site required no package installation, build step, API key, or configuration example.
- The README described the project and the basic search workflow. It lacked setup instructions, details about data collection and persistence, learning topics, and limitations.
- The site credited TVmaze in plain text without a link back. The README lacked API licensing information, and the repository declared no source-code license. HTTP `429` responses received the same generic message as other API failures.

## Review and changes

| Finding | Response and status |
| --- | --- |
| Submission documentation | [README.md](README.md) now covers purpose, data collection, data persistence, user interaction, setup, learning, and limitations and assistance. It documents the HTTPS endpoints, JSON responses, poster requests, temporary page memory, and optional local HTTP server. It preserves the live website link, acknowledges ChatGPT and Codex, and describes project techniques without adding personal learning claims. |
| Local file exclusions | [.gitignore](.gitignore) excludes macOS Finder metadata, local environment files, and JetBrains and VS Code settings. It allows a future `.env.example` to be tracked. Representative paths were checked against the rules. |
| TVmaze attribution and licensing | [index.html](index.html) now links the header credit to TVmaze. [style.css](style.css) keeps the link in the existing attribution color. The README documents the TVmaze API's CC BY-SA terms and distinguishes API data licensing, poster image rights, and source-code licensing. Poster rights and full license compliance remain unverified. No source-code license was added. |
| Rate-limit handling | [script.js](script.js) handles HTTP `429` in both show search and episode retrieval. The affected panel asks the user to wait a few seconds and retry manually. Other HTTP failures retain their generic messages and include the status in the browser console. JavaScript syntax was checked. The audits did not independently exercise the rate-limit path in a browser. |
| Demonstration | The supplied [screenshot](screenshots/demo.png) is now stored in the project and embedded in the README. It shows the home screen with the search form and empty results and episode panels. |

## Second audit

The second read-only audit checked the working files, Git status and index, the four local commits, and two unreachable Git blobs. The working README covered all seven submission requirements, and the ignore rules matched the intended local paths. The credential checks found no obvious secrets or credentials in the reviewed content. The commit email metadata remained present.

The second audit found that the updated README, site changes, and `.gitignore` were still local and outside the current commit. It also found the screenshot was absent at the time. The screenshot has since been added and its README reference verified locally. The submission changes are still uncommitted.

## Manual testing and Git history

The user manually tested the updated website and reported that it works. The report did not specify which cases were tested.

The effective Git email configuration for this repository was verified locally. The configured email and the effective author and committer identities use the GitHub `noreply` domain. This check verified the local configuration and identity format.

The user explicitly chose to retain the existing Git history, acknowledging that the historical commit email addresses remain visible in that history and will be visible to anyone who can access the commits after publication. The current `noreply` configuration applies to new commits and leaves existing metadata intact.

## Remaining limitations and verification boundaries

- The credential checks were heuristic. An audit with no matches does not prove the repository is safe to publish.
- GitHub repository visibility, remote-only history, the live GitHub Pages deployment, and third-party logging and retention were outside the verification scope.
- TVmaze availability, rate limits, and data coverage still affect the app. Poster image rights remain unverified.
- The project changes and this audit are local. No Git history was rewritten, and nothing was committed or pushed as part of this review.
