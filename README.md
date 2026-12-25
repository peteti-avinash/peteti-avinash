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

Fixes I've sent:

- [jq](https://github.com/jqlang/jq/pull/3886) (merged), the command-line JSON processor: `frexp` returned a random exponent for infinity and nan on Alpine Linux
- Sent to jq as well: [read fractional seconds with `%f` in `strptime`](https://github.com/jqlang/jq/pull/3891), asked for since 2017
- [Commitizen](https://github.com/commitizen/cz-cli/pull/1082), prompts for commit messages: run the pre-commit hook before the questions instead of after
- [Refined GitHub](https://github.com/refined-github/refined-github/pull/10490) (merged), a browser extension that improves GitHub: show the join date on profiles that load slowly
- [jquery-validation](https://github.com/jquery-validation/jquery-validation/pull/2543) (merged): don't read an empty `max` or `maxlength` as 0. Also sent: [apply rules to every selected field](https://github.com/jquery-validation/jquery-validation/pull/2544)
- [FreshRSS](https://github.com/FreshRSS/FreshRSS/pull/9915) (merged): stop quoted searches such as `"-50%"` from turning into their opposite when saved in a filter. Also merged: [find text such as `"#1"` instead of a tag](https://github.com/FreshRSS/FreshRSS/pull/9921)
- [SfePy](https://github.com/sfepy/sfepy/pull/1331) (merged), finite element analysis in Python: installing from source works again after a build tool was rewritten
- [RSS-Bridge](https://github.com/RSS-Bridge/rss-bridge/pull/5337) (merged): document two network settings. Also sent: [keep apostrophes and hashtags in Instagram captions whole](https://github.com/RSS-Bridge/rss-bridge/pull/5343)
- [Waybar](https://github.com/Alexays/Waybar/pull/5594), a status bar for Wayland desktops: the tray can use its own icon theme
- [nbconvert](https://github.com/jupyter/nbconvert/pull/2398), Jupyter's notebook converter: keeps images from HTML tags in PDF exports, asked for since 2017
- [SnappyMail](https://github.com/the-djmaze/snappymail/pull/2249), webmail client: updates an outdated extension that stopped activation and upgrades on Nextcloud 35
- [Glance](https://github.com/glanceapp/glance/pull/1200), self-hosted dashboard: shows the Pi-hole graph when less than 24 hours of history is returned
- [HestiaCP](https://github.com/hestiacp/hestiacp/pull/6230), web hosting control panel: a failed WordPress quick install is no longer reported as a success
- [js-beautify](https://github.com/beautifier/js-beautify/pull/2653), code formatter for JavaScript, CSS and HTML: piping non-English text through the Python version no longer fails or garbles it
- [laravel-medialibrary](https://github.com/spatie/laravel-medialibrary/pull/4012), file uploads for Laravel models: converted images attached to mails get the right name and type
- [laravel-backup](https://github.com/spatie/laravel-backup/pull/2024), backups for Laravel apps: backup verification no longer fails on broken symlinks and overlapping folders
- [Assimp](https://github.com/assimp/assimp/pull/7223), 3D model import library: no crash on Irrlicht scenes with objects that have no material
- [ShellCheck](https://github.com/koalaman/shellcheck/pull/3700), finds bugs in shell scripts: no false errors for `${$-1}` and other changes to `$$`
- [dompdf](https://github.com/dompdf/dompdf/pull/3881), HTML to PDF converter for PHP: no blank first page when the first element asks for a page break
- [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh/pull/1062), fast raycasting and geometry queries for three.js: correct distances for triangles whose points are all on one line
- [FreeScout](https://github.com/freescout-help-desk/freescout/pull/6012) (merged), a self-hosted help desk: keep the attachments of a saved reply when another user sends it
- [ALE](https://github.com/dense-analysis/ale/pull/5193) (merged), code checking for Vim and Neovim: start one rust-analyzer per workspace instead of one per crate
- [MySQLTuner](https://github.com/major/MySQLTuner-perl/pull/1073), tuning advice for MySQL and MariaDB: stop reporting locked system accounts as insecure
- [Psalm](https://github.com/vimeo/psalm/pull/18322), a type checker for PHP: narrow the key and value types when a `Traversable<int, string>` is asserted
- [LiquidJS](https://github.com/harttle/liquidjs/pull/1085), Shopify's template language in JavaScript: keep emoji whole in `first` and `last`
- [cRonstrue](https://github.com/bradymholt/cRonstrue/pull/512), cron schedules in plain words: say minute or second in the Slovenian text
- [Expr](https://github.com/expr-lang/expr/pull/1062), an expression language for Go: check `x in 1..3` without evaluating `x` twice
- [HTML to Markdown](https://github.com/thephpleague/html-to-markdown/pull/313) for PHP: keep words apart where inline code has a line break
- [Carbon](https://github.com/CarbonPHP/carbon/pull/242), the PHP date library: round correctly to steps such as 90 minutes or 18 months
- [jsdiff](https://github.com/kpdecker/jsdiff/pull/777): keep spaces at the start or end of file names when reading Git patches
- [PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet/pull/5266): read negative currency text such as `-$5` and `($5)` in `VALUE()`
- [js-beautify](https://github.com/beautifier/js-beautify/pull/2628) (merged): stop turning `<!--` comments into code
- [hadolint](https://github.com/hadolint/hadolint/pull/1313): stop asking for `pipefail` in PowerShell Dockerfiles
- [graby](https://github.com/j0k3r/graby/pull/415), the article extractor behind wallabag: fix broken responsive images
- [bash-completion](https://github.com/scop/bash-completion/pull/1811): complete `make` targets when the Makefile has an empty `.SECONDARY:`
- [Winetricks](https://github.com/Winetricks/winetricks/pull/2556): let the Indeo codecs install on current Wine again
- [Prism](https://github.com/PrismJS/prism/pull/4296): stop the Autolinker plugin from turning encoded link text into live HTML
- [drawDB](https://github.com/drawdb-io/drawdb/pull/1281): keep `CURRENT_TIMESTAMP` defaults readable in the DBML editor and export
- [Cboard](https://github.com/cboard-org/cboard/pull/2757) (merged): don't leave the Import button stuck when a file can't be read

[All my pull requests](https://github.com/search?q=author%3Apeteti-avinash+type%3Apr&type=pullrequests)
