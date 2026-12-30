# Changelog

All notable changes to ChatVia.ai are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.6.1] - 2026-12-30

### Added

- Spectra: calls to Perplexity (the web search tools) are recorded, with the
  cost Perplexity reports.

### Changed

- Spectra is updated to 4.5.1, with the newest prices for AI models. It has no
  new migrations.
- PHP and JavaScript packages are updated, among them Laravel 13.50,
  Filament 5.12.7, Livewire 4.4.14, WeasyPrint for PHP 3.0 and Vite 8.4.6.

### Security

- Livewire 4.4.14 fixes a critical security issue: remote code execution
  through paginated components. The admin panel uses Livewire, so upgrade soon.
- The updated packages fix published security issues in the email address
  validator, the Markdown and HTML converters (`league/commonmark`,
  `league/html-to-markdown`), the Excel reader (`openspout/openspout`) and
  `nette/php-generator`.

## [1.6.0] - 2026-12-27

### Changed

- Docker: the image runs PHP 8.6.1. The complete installation stays on
  PHP 8.5, which is still supported; the test suite runs on both.
- PHP packages are updated, among them Laravel 13.49 and Filament 5.12.7.

### Security

- Docker: PHP 8.6.1 includes the PHP security fixes published on
  17 December 2026.
- The updated PHP packages fix published security issues.

## [1.5.2] - 2026-12-18

### Changed

- Spectra is updated to 4.4.4, with the newest prices for AI models. It has no
  new migrations.
- PHP and JavaScript packages are updated, among them Laravel 13.48,
  Filament 5.12.6, Laravel MCP 1.4, Inertia 3.12 and Vite 8.4.4.

### Security

- The updated packages fix published security issues in Symfony (HTTP client,
  HTTP foundation, HTTP kernel, PSR-7 bridge, mailer, MIME, routing,
  serializer, HTML sanitizer, error handler), Guzzle and
  `nette/php-generator`.

## [1.5.1] - 2026-12-09

### Changed

- Spectra is updated to 4.4. It has no new migrations. Its dashboard shows
  the installed version and checks Packagist at most once a day for a newer
  release.
- PHP and JavaScript packages are updated, among them Laravel 13.46,
  Filament 5.12.5 and Vite 8.4.

### Security

- The updated packages fix published security issues in Filament, Laravel,
  Symfony (HTTP client, mailer, routing, serializer, HTML sanitizer), the
  passkey libraries (`web-auth/webauthn-lib`, `spomky-labs/*`), `vue-i18n`
  and `dompurify`.

## [1.5.0] - 2026-11-24

### Added

- Knowledge files: the trained files list has a checkbox on every file, a
  **Select all** box and a **Delete selected** button, to remove several files
  at once. A file that other agents also use is only removed from this agent.
- Spectra: the Maintenance screen's Prices card has a **Recalculate costs**
  button. It prices the stored AI calls again from the price list, so a call
  recorded at $0 before its model had a price gets the right cost.
- Spectra: prices for newer models, among them Claude Fable 5.2, Gemini 4
  Carbon and Neon, and GPT-6.2 Astra and Sol.

### Changed

- Spectra is updated to 4.3. It has no new migrations.
- Spectra records an OpenRouter call under the model id it was called with
  (`anthropic/claude-sonnet-4.5`), not a display name, and takes its cost from
  OpenRouter's answer. Calls recorded before the upgrade keep the old name, so
  for a while the same model can show under two names.
- Packages are updated to their newest releases.

### Security

- Docker: the image runs PHP 8.5.13, which fixes security issues in PHP 8.5.12.
- Docker: the base image is updated to fix an open redirect on addresses that
  start with `/index.php/`, and a missing PHP file is now answered by the web
  server with a 404 and no longer reaches PHP.

## [1.4.0] - 2026-11-07

### Added

- Spectra: a workspace can have its own dashboard. On a workspace's page in the
  admin panel, **More → Create Spectra dashboard** makes a read-only page of that
  workspace's AI calls and nothing else, for its owner. They find it under
  **Workspace → AI usage**, and a reply's trace link in the chat log opens on it
  when the dashboard shows traces. It holds calls recorded after the upgrade.

### Changed

- Spectra is updated to 4.0. Its upgrade adds migrations to the Spectra database,
  which the normal upgrade runs.
- Spectra records each AI call against its workspace, not its conversation. Its
  Trackables screen now lists workspaces; calls recorded before the upgrade keep
  their conversation.

### Removed

- **Allow Spectra access** on a workspace's page. It showed the owner every
  workspace's AI calls. An owner who had it can no longer open Spectra; create a
  dashboard for them instead.

## [1.3.0] - 2026-11-01

### Added

- Live chat: a live chat goes back to the AI when neither the visitor nor the
  teammate has written for a while. The time is set per agent in **Setup →
  Chat Widget → Behavior → Hand back to AI after (minutes)**, from 5 to 1440
  minutes, 30 by default. Before, a chat stayed with the person until someone
  handed it back, so the AI never answered that visitor again.

### Fixed

- Knowledge: chunk summaries and their questions are written in the language of
  the source itself. Before, some models wrote them in another language, such
  as Danish or German summaries for an English page. Conversation starters now
  come from the source's own text, so they keep its language too. Train a
  source again to redo summaries it already has.
- Chat: Markdown is styled while an answer streams in. Before, the markers of
  bold, italic, code and links (such as `**`) showed for a moment and then
  disappeared once the closing half came in. A link still being written shows
  only its text, and an image still being written shows nothing until it is
  complete.
- Chat: when a guardrail or the citation check corrects an answer as it ends,
  the rest of the answer keeps typing at its normal pace. Before, a fast
  model's answer could appear all at once.
- Chat log: the Sentiment and Tone filters also find a conversation when one
  of the visitor's messages has that sentiment or tone. Before, they only
  looked at the whole conversation, which is checked some hours later and can
  differ. So the chats counted on the Sentiment and Tone pages did not show
  in the filtered list.
- Inbox: after you take over a chat, the Inbox shows that you hold it. Before,
  it said a colleague was handling the chat even when you were the only one,
  and hid **Give back to AI** until the page was reloaded.

## [1.2.0] - 2026-10-30

### Added

- Files: a ZIP archive can be uploaded on the **Files** page. It is unpacked on
  the server, folders and archives inside it included, and every file of a type
  the install accepts becomes its own source file, named with its folder
  (`policies/refunds.pdf`). Other formats, locked PDFs, files the workspace
  already holds and files over 50 MB are left out and named in a message after
  the upload. One ZIP holds up to 500 files, nested up to four levels deep. The
  archive itself is not kept.

## [1.1.0] - 2026-10-30

### Added

- Evals: a **Generate with AI** button in the "From knowledge" picker. It asks
  the quick-task model for five questions drawn from a random sample of the
  agent's knowledge, each tied to the passage that answers it, so an agent whose
  sources were trained without mined questions has something to pick. Clicking
  again samples different passages.

### Changed

- Installer: the news question is now a Yes/No on the admin e-mail address
  instead of a separate e-mail field. `--news` / `--no-news` (`CHATVIA_NEWS`)
  replace `--news-email` / `--no-news-email`.
- Installer: the install-count question starts on Yes, and the closing message
  is shown in green.
- `./manage stop` and `./manage uninstall` can take over a hung command, such as
  a restart or upgrade stuck in Docker Compose. They name the running command,
  ask to stop it (`uninstall --yes` does so without asking), end it together
  with what it started, and carry on. Other commands, and a stop from cron,
  still wait as before.

### Fixed

- Installer: the "your own proxy handles HTTPS" choice now writes `APP_BIND_IP`
  and `TRUSTED_PROXIES` the same way the built-in HTTPS modes do, and
  `./manage https off` keeps them when a domain is set. Before, both were left
  to the person with a next-steps line that could not be followed.

## [1.0.0] - 2026-10-29

The first public version of ChatVia.ai.

[Unreleased]: https://github.com/chatvia/chatvia/compare/v1.6.1...HEAD
[1.6.1]: https://github.com/chatvia/chatvia/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/chatvia/chatvia/compare/v1.5.2...v1.6.0
[1.5.2]: https://github.com/chatvia/chatvia/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/chatvia/chatvia/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/chatvia/chatvia/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/chatvia/chatvia/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/chatvia/chatvia/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/chatvia/chatvia/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/chatvia/chatvia/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/chatvia/chatvia/releases/tag/v1.0.0
