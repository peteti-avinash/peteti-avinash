## Hi, I'm Avinash

I'm a software engineer. I build small web and Python tools that work without an account or a server, and I fix bugs in open source projects I find useful.

### Projects

- **[draw.io to Mermaid](https://github.com/peteti-avinash/drawio-to-mermaid)**: turns draw.io flowcharts, class, ER and sequence diagrams into Mermaid text, without uploading them. [Open the converter](https://peteti-avinash.github.io/drawio-to-mermaid/)
- **[audit-overrides](https://github.com/peteti-avinash/audit-overrides)**: fixes the vulnerable nested packages that `npm audit fix` leaves behind, and npm overrides that are not applied, for example in workspaces.
- **[Barabar](https://github.com/peteti-avinash/barabar)**: split group expenses offline, with UPI payments and Splitwise import. [Open the app](https://peteti-avinash.github.io/barabar/)
- **[PlainAudit](https://github.com/peteti-avinash/plainaudit)**: turns any web page into an accessibility report a client can read. [See a sample](https://peteti-avinash.github.io/plainaudit/sample.html)
- **[SureMarks](https://github.com/peteti-avinash/suremarks)**: a free practice test for the NISM Series VIII exam that shows which answers you were sure of and got wrong. [Take the test](https://peteti-avinash.github.io/suremarks/)
- **[Occlusion-aware tracking](https://github.com/peteti-avinash/occlusion-aware-mot)**: following pedestrians through occlusion on MOT17, compared with a SORT baseline.

### Open source

Merged:

- [jq](https://github.com/jqlang/jq/pull/3886), the command-line JSON processor: `frexp` returned a random exponent for infinity and nan on Alpine Linux
- [Refined GitHub](https://github.com/refined-github/refined-github/pull/10490), a browser extension that improves GitHub: show the join date on profiles that load slowly
- [FreshRSS](https://github.com/FreshRSS/FreshRSS/pull/9915), a self-hosted feed reader: quoted searches such as `"-50%"` no longer turn into their opposite when saved in a filter, and [three more search fixes](https://github.com/FreshRSS/FreshRSS/pulls?q=is%3Apr+is%3Amerged+author%3Apeteti-avinash)
- [ALE](https://github.com/dense-analysis/ale/pull/5193), code checking for Vim and Neovim: start one rust-analyzer per workspace instead of one per crate
- [jquery-validation](https://github.com/jquery-validation/jquery-validation/pull/2543), form validation: an empty `max` or `maxlength` is no longer read as 0
- [js-beautify](https://github.com/beautifier/js-beautify/pull/2628), code formatter for JavaScript, CSS and HTML: stop turning `<!--` comments into code
- [NPOI](https://github.com/nissl-lab/npoi/pull/2048), Excel and Word files in .NET: limit how deeply formulas can be nested when they are read
- [laravel-backup](https://github.com/spatie/laravel-backup/pull/2016), backups for Laravel apps: fail when a database name is wrong instead of backing up nothing
- [phpseclib](https://github.com/phpseclib/phpseclib/pull/2609), cryptography in PHP: recognize a certificate's issuer by its key identifier
- [FreeScout](https://github.com/freescout-help-desk/freescout/pull/6012), a self-hosted help desk: keep the attachments of a saved reply when another user sends it

Waiting for review, all asked for by many users:

- [MarkText](https://github.com/marktext/marktext/pull/6337), a Markdown editor: keep the blank lines between blocks
- [Lerna](https://github.com/lerna/lerna/pull/4691), publishing for JavaScript monorepos: allow `lerna publish` with uncommitted changes
- [jq](https://github.com/jqlang/jq/pull/3891): read fractional seconds with `%f` in `strptime`
- [VSCodeVim](https://github.com/VSCodeVim/Vim/pull/10213), Vim keys in VS Code: keep recorded macros after a restart
- [tig](https://github.com/jonas/tig/pull/1481), Git in the terminal: staging lines and word diffs work with wrapped lines

[All merged pull requests](https://github.com/search?q=author%3Apeteti-avinash+type%3Apr+is%3Amerged+-user%3Apeteti-avinash&type=pullrequests) · [everything I've sent](https://github.com/search?q=author%3Apeteti-avinash+type%3Apr&type=pullrequests)
