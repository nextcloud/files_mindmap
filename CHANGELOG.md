<!--
  - SPDX-FileCopyrightText: 2026 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->
# Changelog
All notable changes to this project will be documented in this file.

## 0.2.0

### Changed
- Require Nextcloud 36 and open mind maps with the `@nextcloud/viewer` library, as the viewer app was removed from the server [#375](https://github.com/nextcloud/files_mindmap/pull/375) [#390](https://github.com/nextcloud/files_mindmap/pull/390)

### Fixed
- fix(viewer): keep the editor iframe from overflowing the viewer [#394](https://github.com/nextcloud/files_mindmap/pull/394)

### Other
- Drop the Vue dependencies that are unused since the viewer migration [#387](https://github.com/nextcloud/files_mindmap/pull/387)
- ci: keep stable-0.1 dependencies updated [#391](https://github.com/nextcloud/files_mindmap/pull/391)
- build(deps): require @nextcloud/viewer 2.0.0-beta.20 [#435](https://github.com/nextcloud/files_mindmap/pull/435), [#471](https://github.com/nextcloud/files_mindmap/pull/471)
- build(deps): bump @nextcloud/dialogs from 7.6.0 to 8.0.0 [#468](https://github.com/nextcloud/files_mindmap/pull/468)
- build(deps): bump @nextcloud/files from 4.1.0 to 4.2.0 [#437](https://github.com/nextcloud/files_mindmap/pull/437), [#517](https://github.com/nextcloud/files_mindmap/pull/517)
- build(deps-dev): bump @nextcloud/eslint-config from 9.0.1 to 9.1.0 [#516](https://github.com/nextcloud/files_mindmap/pull/516)
- build(deps): bump fast-xml-parser from 5.11.2 to 5.12.0 [#480](https://github.com/nextcloud/files_mindmap/pull/480)
- build(deps): bump lodash and @microsoft/api-extractor [#478](https://github.com/nextcloud/files_mindmap/pull/478)
- build(deps): bump tar and opensheetmusicdisplay [#500](https://github.com/nextcloud/files_mindmap/pull/500)
- build(deps): bump dompurify from 3.4.16 to 3.4.17 [#441](https://github.com/nextcloud/files_mindmap/pull/441)
- build(deps): bump follow-redirects from 1.16.0 to 1.16.1 [#413](https://github.com/nextcloud/files_mindmap/pull/413)
- build(deps-dev): bump fast-uri from 3.1.8 to 3.1.9 [#442](https://github.com/nextcloud/files_mindmap/pull/442)
- fix(deps): fix npm audit [#418](https://github.com/nextcloud/files_mindmap/pull/418), [#470](https://github.com/nextcloud/files_mindmap/pull/470), [#477](https://github.com/nextcloud/files_mindmap/pull/477), [#489](https://github.com/nextcloud/files_mindmap/pull/489), [#494](https://github.com/nextcloud/files_mindmap/pull/494), [#499](https://github.com/nextcloud/files_mindmap/pull/499), [#503](https://github.com/nextcloud/files_mindmap/pull/503), [#508](https://github.com/nextcloud/files_mindmap/pull/508), [#511](https://github.com/nextcloud/files_mindmap/pull/511), [#521](https://github.com/nextcloud/files_mindmap/pull/521)
- fix(build): restore LF line endings in the Makefile [#454](https://github.com/nextcloud/files_mindmap/pull/454)

## 0.1.7

### Other
- fix(deps): fix npm audit [#522](https://github.com/nextcloud/files_mindmap/pull/522)
- build(deps): bump @nextcloud/files from 4.1.1 to 4.2.0 [#519](https://github.com/nextcloud/files_mindmap/pull/519)
- build(deps-dev): bump @nextcloud/eslint-config from 9.0.1 to 9.1.0 [#520](https://github.com/nextcloud/files_mindmap/pull/520)
- fix(l10n): Update translations from Transifex, now synced to this branch by the Transifex bot [#524](https://github.com/nextcloud/files_mindmap/pull/524)

## 0.1.6

### Added
- feat(viewer): export FreeMind and XMind maps as KityMinder (.km) files [#466](https://github.com/nextcloud/files_mindmap/pull/466)

### Fixed
- fix(viewer): do not start a save while another one is running [#460](https://github.com/nextcloud/files_mindmap/pull/460)
- fix(viewer): save on Ctrl+S wherever the focus is [#460](https://github.com/nextcloud/files_mindmap/pull/460)
- fix(viewer): do not open the previous mind map when the file is unknown [#460](https://github.com/nextcloud/files_mindmap/pull/460)
- fix(backend): tell users their mind map was not saved, and log why [#462](https://github.com/nextcloud/files_mindmap/pull/462)
- fix(editor): place node text in Firefox where Chrome places it [#464](https://github.com/nextcloud/files_mindmap/pull/464)

### Other
- fix(deps): fix npm audit [#469](https://github.com/nextcloud/files_mindmap/pull/469), [#476](https://github.com/nextcloud/files_mindmap/pull/476), [#488](https://github.com/nextcloud/files_mindmap/pull/488), [#495](https://github.com/nextcloud/files_mindmap/pull/495), [#498](https://github.com/nextcloud/files_mindmap/pull/498), [#502](https://github.com/nextcloud/files_mindmap/pull/502), [#507](https://github.com/nextcloud/files_mindmap/pull/507), [#510](https://github.com/nextcloud/files_mindmap/pull/510)
- fix(l10n): update translations from main [#473](https://github.com/nextcloud/files_mindmap/pull/473)
- build(deps): bump fast-xml-parser from 5.11.2 to 5.12.0 [#481](https://github.com/nextcloud/files_mindmap/pull/481)
- build(deps): bump lodash and @microsoft/api-extractor [#479](https://github.com/nextcloud/files_mindmap/pull/479)
- fix(l10n): update translations from main [#512](https://github.com/nextcloud/files_mindmap/pull/512)

## 0.1.5

### Added
- XMind import: formatting, notes, labels as tags, attached images and folded branches [#430](https://github.com/nextcloud/files_mindmap/pull/430)

### Fixed
- fix(xmind): open maps saved with XMind 2020 and later [#427](https://github.com/nextcloud/files_mindmap/pull/427)
- fix(viewer): say when changes to a mind map are not saved [#426](https://github.com/nextcloud/files_mindmap/pull/426)
- fix(editor): accept http(s) addresses for linked images [#425](https://github.com/nextcloud/files_mindmap/pull/425)
- fix(editor): fit translated labels into the menus [#428](https://github.com/nextcloud/files_mindmap/pull/428)
- fix(viewer): load the stylesheet of a legacy theme into the editor again, so admins can restyle it [#433](https://github.com/nextcloud/files_mindmap/pull/433)
- fix(viewer): translate the editor's messages [#447](https://github.com/nextcloud/files_mindmap/pull/447)

### Other
- fix(l10n): update translations from main [#450](https://github.com/nextcloud/files_mindmap/pull/450)
- build(appstore): leave development files out of the app package [#453](https://github.com/nextcloud/files_mindmap/pull/453)

## 0.1.4

### Added
- FreeMind import: notes, folded branches, text style and colours, icons as emoji, and names and links for image-only nodes [#408](https://github.com/nextcloud/files_mindmap/pull/408)
- feat(editor): name exported files after the mind map [#398](https://github.com/nextcloud/files_mindmap/pull/398)
- Scroll the mind map horizontally with Shift+wheel [#403](https://github.com/nextcloud/files_mindmap/pull/403)

### Fixed
- fix(freemind): load FreeMind files again, including formatted text of FreeMind 0.8 and later, and explain when a file is not a FreeMind map [#408](https://github.com/nextcloud/files_mindmap/pull/408)
- fix(editor): size nodes correctly after expanding a collapsed branch [#410](https://github.com/nextcloud/files_mindmap/pull/410)
- fix(editor): wheel scrolling and Ctrl+wheel zoom in Firefox, and zoom on touchpad pinches and small steps [#403](https://github.com/nextcloud/files_mindmap/pull/403)
- fix(sharing): load mind maps from subfolders of public shares [#401](https://github.com/nextcloud/files_mindmap/pull/401)
- fix(editor): show the editor in regional and formal language variants [#396](https://github.com/nextcloud/files_mindmap/pull/396)
- Load the editor logic from a hashed chunk, so updates don't run stale cached code [#393](https://github.com/nextcloud/files_mindmap/pull/393)
- Lift vue to 3.5.44 [#393](https://github.com/nextcloud/files_mindmap/pull/393)
- Show the message when opening a mind map fails, and resolve chunk URLs through window.OC [#393](https://github.com/nextcloud/files_mindmap/pull/393)

### Other
- Drop vite-plugin-static-copy [#393](https://github.com/nextcloud/files_mindmap/pull/393)

## 0.1.3

### Fixed
- fix(sharing): fix public share viewing and password-protected shares [#362](https://github.com/nextcloud/files_mindmap/pull/362)

### Other
- build(deps): upgrade vendored jQuery to 3.7.1 and fix deprecated-global lint [#363](https://github.com/nextcloud/files_mindmap/pull/363)

## 0.1.2

### Fixed
- fix(sharing): require read permission to load files from public shares [#355](https://github.com/nextcloud/files_mindmap/pull/355)

## 0.1.1

### Fixed
- Restore the AutoSave, Save and Export controls in the editor header [#335](https://github.com/nextcloud/files_mindmap/pull/335)

### Other
- docs(agents): sync agent rules with nextcloud/.github#774 [#336](https://github.com/nextcloud/files_mindmap/pull/336)

## 0.1.0

### Added
- Support Nextcloud 32 and update old packages like jQuery [#233](https://github.com/nextcloud/files_mindmap/pull/233)
- Support Nextcloud 33 [#243](https://github.com/nextcloud/files_mindmap/pull/243)
- feat: make NC34 compatible [#247](https://github.com/nextcloud/files_mindmap/pull/247)
- Prompt for the file name when creating a mind map [#280](https://github.com/nextcloud/files_mindmap/pull/280)

### Fixed
- fix: header buttons overlap [#225](https://github.com/nextcloud/files_mindmap/pull/225)
- fix: Update CSP API calls for Nextcloud 31+ compatibility [#265](https://github.com/nextcloud/files_mindmap/pull/265)
- Ensure the viewer HTML is revalidated after updates, to avoid stale cached assets [#276](https://github.com/nextcloud/files_mindmap/pull/276)
- Build the editor script to `js/viewer.js` again after the vite-plugin-static-copy upgrade [#303](https://github.com/nextcloud/files_mindmap/pull/303)

### Other
- fix(transifex): Add transifex setup [#219](https://github.com/nextcloud/files_mindmap/pull/219)
- chore(i18n): Aligned spelling of "mind map" and fixed grammar [#221](https://github.com/nextcloud/files_mindmap/pull/221)
- Update meta-data and docs to reflect the new repository home [#235](https://github.com/nextcloud/files_mindmap/pull/235) [#236](https://github.com/nextcloud/files_mindmap/pull/236)
- feat: add tests [#248](https://github.com/nextcloud/files_mindmap/pull/248)
- Update authors and add the publishing workflow [#261](https://github.com/nextcloud/files_mindmap/pull/261)
- Add a general authors file [#277](https://github.com/nextcloud/files_mindmap/pull/277)
- Update screenshots [#278](https://github.com/nextcloud/files_mindmap/pull/278)
- Add SPDX headers [#279](https://github.com/nextcloud/files_mindmap/pull/279)
- ci: Add dependabot dependency updates [#291](https://github.com/nextcloud/files_mindmap/pull/291)
- Update actions from org [#302](https://github.com/nextcloud/files_mindmap/pull/302)
- Add AI policy check and a starting point for AGENTS.md [#304](https://github.com/nextcloud/files_mindmap/pull/304) [#305](https://github.com/nextcloud/files_mindmap/pull/305)
- ci: Add release-relay for testing purposes [#309](https://github.com/nextcloud/files_mindmap/pull/309)
- ci: Add npm job from org [#328](https://github.com/nextcloud/files_mindmap/pull/328)

## 0.0.34

### Other
- Update links to the new repository location
- Build and publish releases with the new release workflow

## 0.0.33

### Added
- Support Nextcloud 31

## 0.0.32

### Added
- Sharing support

### Other
- Optimize the code structure

## 0.0.31

Pre-release.

### Added
- Compatibility with Nextcloud 28

## 0.0.30

### Fixed
- Public shared mind maps are no longer openable, only downloadable [#187](https://github.com/nextcloud/files_mindmap/issues/187)

## 0.0.29

### Fixed
- Move from `app.php` to the Nextcloud 20 `Application.php` [#184](https://github.com/nextcloud/files_mindmap/issues/184) [#186](https://github.com/nextcloud/files_mindmap/issues/186)

## 0.0.28

### Added
- Support Nextcloud 26 and 27
- Polish translation

### Fixed
- Menu overlapping while previewing images [#182](https://github.com/nextcloud/files_mindmap/issues/182)

## 0.0.27

### Added
- Support Nextcloud 25

## 0.0.26

### Added
- Support Nextcloud 23 and 24
- Optimistic file locking [#120](https://github.com/nextcloud/files_mindmap/issues/120)

## 0.0.25

### Changed
- Support Nextcloud 22 only

## 0.0.24

### Added
- Support Nextcloud 21

## 0.0.23

### Added
- Support Nextcloud 20

### Changed
- Make the "saving file" and "file saved" messages of autosave less prominent [#130](https://github.com/nextcloud/files_mindmap/issues/130)

### Fixed
- Export does not work at all in Chromium-based browsers [#121](https://github.com/nextcloud/files_mindmap/issues/121)

## 0.0.22

### Fixed
- Can't save from a shared link: `this.isSupportedMime is not a function` [#109](https://github.com/nextcloud/files_mindmap/issues/109)

## 0.0.21

### Fixed
- Open a mind map in a shared link folder [#101](https://github.com/nextcloud/files_mindmap/issues/101)
- XMind files with a modified title width fail to load [#105](https://github.com/nextcloud/files_mindmap/issues/105)

### Other
- Update the French translation

## 0.0.20

### Fixed
- A new file cannot be opened after creating it [#94](https://github.com/nextcloud/files_mindmap/issues/94)

## 0.0.19

### Added
- Read-only support for the FreeMind format (`*.mm`)
- Read-only support for the XMind format (`*.xmind`)

### Fixed
- Conflicts caused by Symfony in the News app 18.x

## 0.0.18

### Added
- Autosave [#85](https://github.com/nextcloud/files_mindmap/issues/85)
- Icon for the mind map mimetype [#73](https://github.com/nextcloud/files_mindmap/issues/73)
- Show the file name when opening a mind map file [#80](https://github.com/nextcloud/files_mindmap/issues/80)

## 0.0.17

### Added
- Traditional Chinese, Italian and French translations, and updates to several others

## 0.0.16

### Added
- Support Nextcloud 18 and 19

## 0.0.15

### Added
- Export to PDF, Markdown and text [#50](https://github.com/nextcloud/files_mindmap/issues/50)

## 0.0.14

### Added
- Collaborative editing through share links [#25](https://github.com/nextcloud/files_mindmap/issues/25)
- Russian translation

### Fixed
- Links in notes open in the current window
- Cannot open mind map files in the browser after upgrading Nextcloud [#46](https://github.com/nextcloud/files_mindmap/issues/46)
- Cannot open a copy of a mind map file [#48](https://github.com/nextcloud/files_mindmap/issues/48)

## 0.0.13

### Fixed
- Incomplete display at low resolutions

## 0.0.12

### Added
- Support Nextcloud 16

### Fixed
- Several bugs

## 0.0.11

### Added
- Support Nextcloud 15

## 0.0.10

### Added
- Slovak translation [#13](https://github.com/nextcloud/files_mindmap/issues/13)
- French translation [#8](https://github.com/nextcloud/files_mindmap/issues/8) [#9](https://github.com/nextcloud/files_mindmap/issues/9)

### Fixed
- Blank page in Safari

## 0.0.9

### Fixed
- Bug fixes

## 0.0.8

### Fixed
- Bug fixes

## 0.0.7

### Added
- Internationalization of the app

## 0.0.6

### Added
- Multi-language support for the app

## 0.0.5

### Added
- Multi-language support
- Upload local images
- Export files

## 0.0.4

### Fixed
- Bug fixes

## 0.0.3

First release.
