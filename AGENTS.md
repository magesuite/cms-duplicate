# MageSuite_CmsDuplicate

## Overview

- Module: `MageSuite_CmsDuplicate`
- Namespace: `MageSuite\CmsDuplicate`
- Package: `creativestyle/magesuite-cms-duplicate`
- GitLab repo: `magesuite/cms-duplicate`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Cms`: page/block repositories, the page grid action column
  - `MageSuite_ContentConstructorAdmin` (not declared in `module.xml` or `composer.json`): `XmlToComponentConfigurationMapper` / `ComponentConfigurationToXmlMapper` to read and rewrite the content constructor components stored in `layout_update_xml`
- ACL: `Magento_Cms::save` (both controllers)

## Summary

Adds a "Duplicate" action to the admin CMS page grid that opens a slide-in modal asking for a new URL key and title, and copies the page. Paragraph and static CMS block components of the content constructor can optionally be copied too, each under a new block identifier and title, and the copy's components are rewired to the new blocks; unchecked blocks stay shared with the original page.

## Features

### 1. Duplicate action in the CMS page grid (MGS-5142)

- Entry:
  - `Plugin/AddDuplicateCmsButtonToGrid.php`, `afterPrepareDataSource` on `Magento\Cms\Ui\Component\Listing\Column\PageActions`, `etc/di.xml` (global), sortOrder 10
  - `view/adminhtml/layout/cms_page_index.xml` adds `duplicate_modal.phtml` with the global JS `openDuplicateCmsPageModal(pageId, url)`
  - route `cmspageduplicate` (`etc/adminhtml/routes.xml`): `Controller/Adminhtml/Duplicate/Form.php` (GET, renders `Block/Adminhtml/Duplicate/Form.php` + `form.phtml` as raw HTML), `Controller/Adminhtml/Duplicate/Duplicate.php` (POST, JSON)
- Logic:
  - grid link is a `javascript:` href; the modal loads the form via AJAX, posts it via `$.post` with the form key and reloads the grid on success; errors are shown as an admin notification
  - JS validation only checks that the new identifiers differ from the old ones; uniqueness is enforced on save (page: Magento's "URL key for specified store already exists"; blocks: `PageDuplicator::validateIfNewBlocksIdentifiersDoesNotExist()`)
- Gotchas:
  - the cms-tag-manager `BeforeCmsPageSave` observer clears `cms_image_teaser` when the request has params but no teaser value, so a duplicated page loses its Image Teaser when that module is installed

### 2. Page and block copy (`Service/PageDuplicator.php`)

- Logic:
  - clones the loaded page (store assignment, content, layout, meta included), resets ID, sets new identifier/title, saves via `$page->save()`
  - offered blocks: components of type `paragraph` (`data.blockId`) and `static-cms-block` (`data.identifier`); paragraphs without `blockId` (migrated, inline content) are skipped and copied as part of the page XML
  - for each checked block: clone with new identifier/title, then the matching component gets the new `blockId` (paragraph) or new `identifier` (static block) and the new title
  - controller wraps the whole operation in a DB transaction and rolls back on any exception
- Gotchas:
  - components are matched by the component `id` from the content constructor XML; the form posts `blockCopy[]`, `blockId[<componentId>]`, `blockIdentifier[...]`, `blockTitle[...]`
  - in the controller `$connection` is assigned inside the `try` after `getBlockData()`; an exception before that hits `rollBack()` on an undefined variable

## Known inaccuracies

- `etc/changelog.xml` has a single entry (2.0.6, MGS-5142) and points to a GitHub URL; later changes (MGS-5680 admin controller hardening, MGS-5897 form escaping) are not listed
- `etc/module.xml` does not sequence `MageSuite_ContentConstructorAdmin`, whose classes are required

## Tests

- `Test/Integration/Service/PageDuplicatorTest.php`: data copy, duplicate URL key, missing source page, block copy and rewiring, migrated paragraphs, only selected blocks copied, existing block identifier rejected
- `Test/Integration/Controller/Adminhtml/Duplicate/DuplicateTest.php`: controller success, same identifier error, missing page error with no page left behind
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-cms-duplicate/Test/Integration/` (run as in `mgs-cli`)
- Not covered: the grid plugin, the form block and the modal JS
