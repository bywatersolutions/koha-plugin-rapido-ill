# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.3.3] - 2026-12-24

### Fixed
- [#236] Lent items lost their holding library when `sync_requests.pl` checked them out, which happens on `ITEM_RECEIVED` or `ITEM_IN_TRANSIT` for a lending request with no current checkout. Cronjobs have no session library, so the item's holding library and the checkout's library were set to `NULL`. The item's holding library is now kept, falling back to its home library. Items already affected are not repaired

## [3.3.2] - 2026-12-16

### Fixed
- `sync_requests.pl` failed a whole pod with "encountered object '...', but neither allow_blessed..." when one request raised an exception object (e.g. a broken foreign key): the error was put in the sync log as an object, which couldn't be saved as JSON. The error is now stored as text, and foreign key errors include the column and value
- Creating a lending request for an agency mapped to a patron that no longer exists failed with an `illrequests_bnfk` foreign key error. It now fails that request with an error naming the agency, pod and missing `patron_id`. Run `manage_agencies.pl --sync` to recreate the patron
- Creating a lending request for an agency with no patron mapping died with `Can't locate object method "throw" via package "RapidoILL::Exceptions"` instead of reporting the missing mapping
- `ITEM_RECEIVED` on a lending request with no checkout died with `Can't call method "barcode" on an undefined value`: the item was looked up by barcode using Rapido's `itemId`, which is the Koha itemnumber

## [3.3.1] - 2026-12-09

### Fixed
- [#233] Loading the plugin (e.g. when the REST API starts, or when Koha installs or upgrades plugins) no longer replaces Koha's database connection, which lost the transaction in progress and made the new connection wait on its locks (lock wait timeouts, e.g. in Koha's plugin tests), and broke other plugins' tests just by having this plugin installed; the plugin's tables are registered in the connection in use instead

## [3.2.0] - 2026-11-20

### Added
- [#214] New per-pod `force_complete_patrons` setting limiting the *Force complete (local only)* and *Force Cancel* actions to the listed patrons and superlibrarians. Patrons are picked with a patron search in the configuration GUI (*Workflows* tab). Other staff don't see the buttons and are blocked if they submit the action directly. Once any pod has a list, requests whose pod is missing or no longer configured are limited to superlibrarians. Unset everywhere keeps the current behaviour (everyone)
- [#214] *Force complete (local only)* is now offered on unshipped lending requests (`O_ITEM_REQUESTED`), so they can be closed when cancelling through Rapido fails

### Changed
- [#214] *Force Cancel* is now offered whenever cancelling an unshipped borrowing request through Rapido fails, not only when Rapido reports it has no request to cancel. The warning says which case it is

## [3.1.3] - 2026-11-17

### Fixed
- `notices_content` no longer adds an empty `old_issues` key to the caller's `tables` for `CHECKIN*` notices when none was passed

## [3.1.2] - 2026-11-17

### Fixed
- The configuration GUI read numeric pod names wrong and saved them back changed: long ones were rounded (`559409814110000041` became `559409814110000060`) and ones with leading zeros were read as octal. It now reads the YAML the way the plugin does, keeping them as written, and no longer quotes them when saving. Pods also keep their order: numeric pod names used to be moved first

### Added
- `notices_content` now provides ILL request data to `CHECKIN*` notices: `CHECKIN` gets it at the top level (like `HOLD*` notices) and, together with `CHECKINSLIP`, under `checkins`, keyed by `issue_id`

## [3.1.1] - 2026-11-17

### Fixed 
- Improper saving of some elements from the UI 

## [3.1.0] - 2026-11-13

### Fixed
- [#230] Force cancel was never offered when Rapido rejected a borrower cancellation with HTTP 400 "No circulation request processable", showing a raw exception and "Try again?" instead. Since [#182] wrapped 4xx/5xx errors in `ExternalRequestRejected`/`ExternalRequestFailed`, `Backend::borrower_cancel` no longer recognised the 400; it now unwraps `original_exception` before checking

## [3.0.0] - 2026-10-30

### Fixed
- [#228] The task queue daemon kept running outdated code after a Koha or plugin upgrade, failing tasks against the updated database (e.g. `Unknown column 'me.processfee'` on lender checkouts after upgrading to Koha 26.05). It now exits when it detects an upgrade so systemd restarts it with the new code, and pauses while a Koha database update is pending
- Updated README related to [#150]

### Added
- [#228] `koha-rapidoill-task-queue@.service` templated systemd unit, tied to the Koha instance and restarted by Koha package upgrades
- [#228] `--version_check_interval` option for `task_queue_daemon.pl` (default: 60 seconds)
- [#229] Add 4 reports to automatically install on plugin install

## [2.4.0] - 2026-10-28

### Fixed
- Failing API tests when there are multiple plugins installed
- [#150] Add a GUI for the config page

## [2.3.0] - 2026-10-16

### Fixed
- [#221] Restore cancellation notices
- [#224] `notices_content` no longer attaches an arbitrary hold to `HOLD*` notices sent without one (e.g. the plugin's print slip), and now also finds the ILL request when the hold is passed as a plain `reserve_id`

### Added
- [#225] Mock Rapido API `POST /control/reset?unique_circ_ids=1` gives every circId a per-run suffix (e.g. `CIRC001-1760550000`) until the next reset, so a scenario can be re-run against the same Koha without clearing the previous run's requests
- [#202] Mock Rapido API scenarios for the unship flow: `borrowing_unship_reship` (lender unships, another copy available → `PATRON_HOLD`, then re-ships and completes) and `borrowing_unship_cancel` (unship with no copy → `OWNING_SITE_CANCEL`). The mock now assigns strictly increasing `lastUpdated` per scenario step so multi-step transitions for the same circId are processed as updates

## [2.2.0] - 2026-09-16

### Added
- [#202] Handle a lending library un-shipping an item that was already shipped. On an incoming `PATRON_HOLD` for a request at `B_ITEM_REQUESTED` or `B_ITEM_SHIPPED`, the plugin now tears down the virtual bib/item/hold, removes the item-specific attributes, and reverts the request to `B_ITEM_REQUESTED`. `OWNING_SITE_CANCEL` also clears the item-specific attributes now
- [#202] Record a paper trail for each unship: an `unshipped` timestamp, an `unship_count` running counter, and `last_unship_state` attributes on the ILL request (the status change is also captured in Koha's ILL request status log)

## [2.1.1] - 2026-09-16

### Fixed
- [#223] Borrowing requests no longer create duplicate virtual bib/item records (one with the original barcode and one with a `-N` suffix) when a creation action is replayed. `item_shipped` and `borrower_receive_unshipped` now skip creation when the request already has a virtual record

### Added
- [#223] `scripts/cleanup_duplicate_virtual_records.pl` to remove the orphan duplicate virtual records left behind by the bug above. Defaults to a dry run; use `--confirm` to delete. Only removes orphan records whose duplicate pair is entirely plugin-generated; legitimate collisions with real owned items are left untouched

## [2.1.0] - 2026-09-01

### Added
- [#219] Validate `central_item_type_mapping` targets in the configuration check: a mapping entry pointing to an item type that is not defined in Koha is now reported on the configuration page (previously it silently fell back to `default_item_type`)
- [#219] Document the `central_item_type_mapping` option, which maps Rapido `centralItemType` values to local Koha item types so circulation and fine rules apply per item type on the borrowing side

## [2.0.0] - 2026-08-31

### Changed
- [#220] Due dates are now ILS-defined: the checkout due date calculated by Koha's circulation rules is authoritative on both the borrowing and lending sides. The Rapido `dueDateTime`/`dueDate` is still captured on the sync (circ_action) records but is no longer applied to checkouts or ILL requests
- [#220] Borrower renewal requests now send the plain ILS due date to Rapido, without adding a buffer period

### Removed
- [#220] **Breaking:** removed the due-date buffer machinery: the `process_due_date_with_buffer()` and `add_buffer_to_due_date()` plugin methods and the `due_date_buffer_days` / `renewal_buffer_days` configuration options. These are no longer used now that due dates are ILS-defined; remove them from your plugin configuration

### Migration notes
- Existing loans are left untouched: their current due dates (as previously set from Rapido) are preserved. Only new checkouts and renewals after the upgrade use ILS-calculated due dates

## [1.10.4] - 2026-08-27

### Fixed
- [#222] `after_circ_action` no longer skips checkins for patrons whose privacy is set to 'never', where Koha hands the hook an already anonymized checkout

## [1.10.3] - 2026-08-10

- [#218] `delete_virtual_biblio` now cancels holds and returns checkouts before deleting items, fixing `return_uncirculated` (and `force_complete`) leaving orphan records behind

## [1.10.2] - 2026-08-06

### Fixed
- [#215] Hold slip lookup now uses `circulation` module, matching where HOLD_SLIP is defined in Koha
- [#217] Add missing executable flag on test files
- [#217] Add Test::NoWarnings to test files
- [#217] Fix spelling errors in prose and CHANGELOG
- [#217] Add cpanfile declaring external dependencies
- [#217] Fix missing template filters (XSS prevention)
- [#217] Add CSP nonce to all script and style tags
- [#217] Fix Perl::Critic violations (unused variables, return undef)

## [1.10.1] - 2026-07-21

### Added
- [#216] Dedicated `force_complete_lender` method for lending-side force complete with proper check-in, hold cancellation, status guards, and lender-specific confirmation template
- [#204] Wire missing status transitions with try-then-force-local pattern

## [1.10.0] - 2026-06-23

### Added
- [#211] ILL request link in sync logs detail modal
- [#212] Activity charts on status page (sync trends, action distribution)
- [#213] Force complete action for stuck requests (local only, no Rapido notification)

### Fixed
- [#200] Print slip 500 error with null biblio_id or deleted patron

## [1.9.0] - 2026-06-11

### Added
- [#209] Circulation actions browsing page with column filtering and detail modal
- [#210] Sync logs table for persistent sync run observability with error details

### Fixed
- [#189] Fix agencies API test leaking data from bootstrap

## [1.8.8] - 2026-06-10

### Fixed
- [#207] Biblio and item never created when first sync encounters a request already at ITEM_SHIPPED state

### Added
- [#208] Automate CHANGELOG stamping in release workflow (preversion/postversion scripts)

### Changed
- [#201] Update GitHub Actions to Node.js 24 runtime

## [1.8.8] - 2026-04-24

### Fixed

- [#200] Print slip 500 error when notice template is missing — guard `GetPreparedLetter` return value and log warning

## [1.8.7] - 2026-04-24

### Fixed

- [#199] Fix template path in `t/04-backend-templates.t` — test looked in `templates/intra-includes/` instead of `intra-includes/`

## [1.8.6] - 2026-04-23

### Fixed

- [#199] ILL backend templates (item_in_transit, item_received) in wrong directory causing template not found errors

## [1.8.5] - 2026-04-20

### Fixed

- [#198] `is_exact_duplicate` does not account for `lastUpdated`, causing repeated renewals to be skipped

## [1.8.4] - 2026-04-16

### Fixed

- [#196] `receive_unshipped` stores `barcode` instead of `itemBarcode` and `callnumber` instead of `callNumber` in ILL request attributes, breaking the `after_circ_action` checkout lookup

## [1.8.3] - Unreleased

### Changed

- [#197] Add `update_with_patron` to `AgencyPatrons` for transactional agency+patron updates
- [#197] Migrate `sync_agencies` from raw SQL to `AgencyPatrons` classes
- [#197] Migrate `manage_agencies.pl` to use `AgencyPatrons` classes, implement delete action
- [#197] Replace `get_patron_id_from_agency` in circulation hook with `AgencyPatrons` search

## [1.8.2] - 2026-04-14

### Added

- [#173] CSV import for agencies with add/update support and auto-patron creation

## [1.8.1] - 2026-04-14

- [#192] Status indicator now links to the status page instead of the admin landing page

## [1.8.0] - 2026-04-14

### Added

- [#194] Agency CRUD page with datatables listing, add/edit modal, and delete confirmation
- [#194] Auto-create patron when adding agency without manual patron_id
- [#194] `AgencyPatrons::create_with_patron` for transactional agency+patron creation
- [#194] `GET /config/pods` API endpoint returning configured pod identifiers
- [#194] Support embedding patron in agencies endpoint via `x-koha-embed: patron`
- [#194] `get_agency_patrons` plugin accessor for agency resultset

## [1.7.2] - 2026-04-13

### Changed

- [#192] Restructure plugin pages: admin landing page with links to configuration, status, and agencies
- [#192] Status and agencies pages served via `tool` method with `page` parameter dispatch
- [#192] Consistent breadcrumbs with Rapido ILL node linking to landing page across all pages
- [#192] Use Koha-native layout with `wrapper-staff-tool-plugin.inc` and `tools-menu.inc` sidebar

## [1.7.0] - 2026-04-13

### Added

- [#190] CRUD REST API endpoints for agency-to-patron mappings (`/agencies`)
- [#190] Bulk creation endpoint for agencies (`POST /agencies/batch`)

### Fixed

- [#191] Require ILL permission for status indicator and admin page

## [1.6.0] - 2026-04-13

### Added

- [#189] Task queue table on admin status page backed by REST API with server-side pagination, sorting, and filtering via kohaTable
- [#189] Incidents table on admin status page backed by REST API with server-side pagination via kohaTable
- [#189] Modal to view affected tasks for each incident with live data from the API
- [#189] New REST API endpoints: `GET /status/tasks` and `GET /status/incidents`
- [#189] Error detail modal for failed/retrying tasks showing status code and response body
- [#189] Dynamic dropdown filters for Action and Status columns via `GET /status/tasks/filters`
- [#189] New REST API endpoint: `GET /status/tasks/filters` returning distinct action and status values

## [1.5.4] - 2026-04-11

### Fixed

- [#188] Skip borrower renewal API call when due date with buffer is in the past
- [#188] Treat Rapido "dueDate already passed" 500 responses as permanent task failure

## [1.5.2] - 2026-04-10

### Fixed

- [#186] Fix borrower renewal sending null dueDateTime to Rapido API causing 500 errors
- [#186] Thread due_date from task payload through BorrowerActions to Client with renewal_buffer_days applied
- [#186] Fix task queue daemon crash on successful task completion (dispatch_task return value used as hashref)

## [1.5.1] - 2026-04-10

### Added

- [#185] Rapido ILL administration/status page accessible from Koha's Administration home
- [#185] Status indicator dot now links to the admin status page

## [1.5.0] - 2026-04-10

### Added

- [#182] Task queue daemon detects Rapido 5xx errors and delays all runnable tasks with configurable backoff (`task_queue_5xx_delay_minutes`, default 20)
- [#182] New `ExternalRequestFailed` and `ExternalRequestRejected` exception types to distinguish server-side (5xx) from client-side (4xx) API errors
- [#182] New `server_status_log` table to record 5xx incidents with pod, status code, affected task IDs, and delayed_until timestamp
- [#182] Mock API `force_5xx`/`clear_5xx` control endpoints for testing backoff behavior
- [#184] Rapido status indicator (colored dot) in the staff interface navbar showing integration health
- [#184] New `/status/api` endpoint returning current Rapido status based on active outages

### Changed

- [#182] Backend action catch blocks now re-throw `RequestFailed` as typed exceptions instead of wrapping in generic `RapidoILL::Exception`
- [#182] Task queue daemon marks 4xx errors as permanent failures (no retry)

## [1.4.10] - 2026-02-25

### Fixed

- [#181] Fix lender-side checkouts using Koha circulation rules instead of Rapido due dates with buffer

## [1.4.9] - 2026-02-25

### Added

- [#180] Add force-cancel confirmation form to borrower_cancel.inc with proper CSRF token and action buttons
- [#180] Add testing scenario for error cancelling workflow

### Changed

- [#180] Allow force-cancelling borrowing requests when Rapido reports the request cannot be cancelled through their system

## [1.4.8] - 2026-02-24

### Fixed

- [#179] Fix all RequestFailed exception handlers to use populated fields
- [#179] Fix undefined response error in get_requests.pl exception handler

## [1.4.7] - 2026-02-23

### Fixed

- [#165] Fix hold priority calculation to use proper priority instead of always setting to 1
- [#178] Remove deprecated reservefee column from bootstrap script
- [#178] Fix mock_config.json to use correct itemId instead of barcode

## [1.4.6] - 2026-02-23

### Fixed

- [#177] Restore dist directory cleanup in gulpfile build process
- [#177] Restore -e flag in sed command for cross-platform compatibility

## [1.4.5] - 2026-02-23

### Fixed

- [#176] Fix receive_unshipped workflow to correctly pass circId to Rapido API
- [#176] Fix exception handling in Backend.pm to check exception type before accessing attributes

## [1.4.4] - 2026-02-12

### Added

- [#169] Add `use Koha::Plugins;` to scripts

### Changed

- [#170] Update mock_config to reflect changes in the plugin
- [#171] Package update tries to delete a file that's not created 

## [1.4.3] - 2027-02-09

### Changed

-[#164] Priority of holds should not be assigned

## [1.4.2] - 2026-02-05

### Added
- [#163] Add in transit buttons to requests in with a renewal status

## [1.4.1] - 2026-02-05

### Changed
- [#145] Update `item_shipped` in LenderActions to process and apply dueDate returned by Rapido API, updating both checkout and ILL request due dates with buffer subtracted
- [#145] Refactor LenderActions.t to use mocked plugin pattern for consistency with BorrowerActions.t
- [#162] CI now tests both fresh install and upgrade path from v1.1.0 to ensure database migrations work correctly
- [#162] CI improvements: use SKIP_L10N=yes to skip translation files, rename instance to 'rapido', fetch full git history

### Fixed
- [#139] Increase `task_queue.pod` column size from VARCHAR(10) to VARCHAR(191) to match `circ_actions.pod` and prevent truncation of longer pod names

## [1.4.0] - 2026-02-04

### Changed
- [#144] Stop sending renewal date in borrower renewal requests - allow Rapido to determine and send the correct due date in the response message

### Removed
- [#144] Remove due date calculation and buffer logic from `borrower_renew()` in BorrowerActions
- [#144] Remove `prevDueDateTime` attribute storage during renewal requests
- [#144] Remove `dueDateTime` parameter requirement from Client `borrower_renew()` method

## [1.3.0] - 2026-02-02

### Added
- [#146] Add `centralItemType` support in ITEM_SHIPPED sync messages with configurable mapping to Koha item types via `central_item_type_mapping` pod configuration
- [#146] Add `get_item_type_from_central()` method to resolve centralItemType integers to Koha item types using configured mapping
- [#146] Add `centralItemType` column to `circ_actions` table to store central item type values

### Changed
- [#146] Update `add_virtual_record_and_item()` to accept optional `item_type` parameter, allowing override of default item type
- [#146] Update `item_shipped` handler to resolve and use centralItemType when present, falling back to `default_item_type` when not mapped or absent

## [1.2.0] - 2026-01-26

### Added
- [#141] Add `delete_virtual_biblio()` wrapper method for safe deletion of virtual biblio records, items, and holds created for ILL requests
- [#142] Add configurable debug logging to `after_circ_action` hook via `debug_after_circ_action` pod configuration option

### Fixed
- [#141] Fix `owner_cancel` in ActionHandler/Borrower to use `delete_virtual_biblio()` instead of non-existent `cleanup_virtual_record()`
- [#141] Update `item_in_transit` in BorrowerActions to use `delete_virtual_biblio()` wrapper with proper error handling
- [#141] Update `return_uncirculated` in BorrowerActions to use `delete_virtual_biblio()` wrapper, eliminating manual item and hold deletion code
- [#143] Increase CI KTD startup timeout from 180 to 240 seconds to prevent random timeout failures

## [1.1.0] 2025-12-19

### Added
- [#140] Buffer day functionality for due dates - adds configurable buffer days that are subtracted from Rapido due dates to create earlier local due dates, ensuring patrons return items with time to spare before the actual Rapido deadline
- [#140] New plugin methods: `process_due_date_with_buffer()` and `add_buffer_to_due_date()` for handling buffer day calculations
- [#140] Buffer day integration in item shipping and renewal workflows - stores original Rapido due date in `dueDateWithBuffer` attribute while using buffered date locally
- [#140] Configuration options: `due_date_buffer_days` and `renewal_buffer_days` for fine-grained control of buffer periods

## [1.0.22] 2025-12-11

### Added
- [#138] Wait for 180 seconds for KTD to startup

## [1.0.21] 2025-12-11

### Added
- [#136] Add pod validation logic to sync_requests.pl to ensure only configured pods are processed
- [#137] Make `b_item_renewal` follow the current pattern of retrieving the pod from the ILL request instead of the task

## [1.0.20] 2025-11-19

### Added
- [#134] Add QueuedTask->reset() method to reset failed tasks back to queued status
- [#134] Add reset_task.pl script to reset tasks by ID, status, action, or pod

## [1.0.19] 2025-11-19

### Fixed
- [#134] Fix HTTP::Response serialization in exceptions - extract status_code, status_message, and response_body instead of serializing the entire response object

## [1.0.18] 2025-11-19

### Fixed
- [#132] Fix LenderActions item_shipped() to use itemId as itemnumber instead of barcode, matching CircAction behavior
- [#132] Add error handling for missing items in item_shipped()
- [#133] Change task_queue.last_error column from VARCHAR(191) to TEXT to prevent error message truncation

## [1.0.17] 2025-11-19

### Changed
- Upgrade build tooling to Gulp 5 to address security vulnerabilities in development dependencies

## [1.0.16] 2025-11-19

### Fixed
- [#130] Fix CircAction item() method to correctly interpret itemId as itemnumber instead of barcode

### Changed
- [#129] Update all license texts to reference "The Rapido ILL plugin" instead of generic "program" language

### Added
- [#130] Add tests for RapidoILL::CircAction item() method to verify correct item retrieval by itemnumber

## [1.0.14] - 2025-11-07

### Fixed
- [#128] Fix receive_unshipped manual step to create holds and store attributes like item_shipped does

## [1.0.13] - 2025-11-05

### Fixed
- [#137] Fix add_virtual_record_and_item parameter names in borrower_receive_unshipped method

## [1.0.12] - 2025-11-05

### Added
- [#126] Add --only-statuses flag to get_requests.pl to show status counts

## [1.0.11] - 2025-11-05

### Fixed
- [#126] Fix error handling in get_requests.pl to show detailed HTTP error information
- [#126] Update valid circulation states documentation (ACTIVE, COMPLETED, INACTIVE, CREATED, CANCELED)

### Added
- [#126] Add --lastcircstate parameter to get_requests.pl for filtering by last circulation state
- [#126] Add --only-statuses flag to get_requests.pl to show status counts

## [1.0.10] - 2025-11-04

### Added
- [#125] Add --circid parameter to get_requests.pl for filtering by specific circulation ID
- [#125] Add --circid parameter to sync_requests.pl for syncing specific circulation ID

## [1.0.8] - 2025-11-04

### Fixed
- [#124] Fix localBibId parameter sent as integer instead of string to Rapido API

### Added
- [#124] Add t::lib::Mocks::Client for HTTP client testing with parameter validation

## [1.0.7] - 2025-10-31

### Fixed
- [#123] Fix duplicate key constraint violations in sync_requests.pl
- [#123] Add is_exact_duplicate() method to prevent database constraint errors
- [#123] Update sync_circ_requests() to skip exact duplicates before insertion

### Added
- [#123] Comprehensive tests for duplicate detection and sync behavior
- [#123] Enhanced documentation for tidy.pl requirement in DEVELOPMENT.md

## [1.0.6] - 2025-10-31

### Added
- [#122] ActionHandler support for OWNING_SITE_CANCEL action
- [#122] B_CANCELLED_BY_OWNER status for owner-initiated cancellations
- [#122] ActionHandler implementation guidelines in DEVELOPMENT.md
- [#122] OWNING_SITE_CANCEL handling in Lender ActionHandler

## [1.0.5] - 2025-10-30

### Added
- [#118] Update `print_slips` for modern Koha features
- [#121] Handle BORROWING_SITE_CANCEL gracefully on the borrowing site (no-op)

## [1.0.4] - 2025-10-27

### Added
- [#117] Command-line script `run_command.pl` for executing Rapido ILL actions on individual requests with support for both lending and borrowing workflows

## [1.0.3] - 2025-10-22

### Added
- [#116] Renewal checkout notes functionality with configurable `renewal_request_note` and `renewal_accepted_note` messages
- [#116] Automatic checkout note creation during Rapido ILL renewal workflows for improved patron communication

## [1.0.2] - 2025-10-15

### Added
- [#112] Added `pickup_location_strategy` configuration for lending sites to choose pickup location (partners_library, homebranch, or holdingbranch)

### Fixed
- [#114] Updated bootstrap script mock server port to match server settings (3000)
- [#113] Fixed QueuedTasks test to account for existing database records, improving test reliability
- [#112] Removed 'fill' and 'transfer' actions from after_hold_action hook to prevent duplicate o_item_shipped events

## [1.0.1] - 2025-10-14

### Added
- [#106] Added config.pl script for configuration management (dump/load YAML configurations)

## [1.0.0] - 2025-10-14

### Fixed
- [#110] Enhanced notices_content hook to work with all hold-related notices (not just HOLD_SLIP)

### Changed
- [#108] Simplified log4perl.conf documentation section to be copy-paste ready with minimal explanatory text
- [#110] Modified letter_code matching from exact 'HOLD_SLIP' to pattern matching /^HOLD/ for broader notice support
- [#111] Added JUnit test results publishing to CI workflow for better test visibility

## [0.9.8] - 2025-09-23

### Fixed
- [#107] Fixed POD documentation in task_queue_daemon.pl for QA compliance

## [0.9.7] - 2025-09-22

### Added
- [#107] Added library_id column to task queue for better context tracking
- [#107] Added context storage and restoration for queued tasks (interface and userenv)
- [#107] Added execute_with_context method for proper task execution environment
- [#107] Added comprehensive test coverage for task queue context handling

### Changed
- [#107] Enhanced task queue daemon to use stored context when executing tasks
- [#107] Modified enqueue method to capture and store execution context

## [0.9.6] - 2025-09-10

### Fixed
- [#105] Fixed PERL5LIB path in systemd unit file to use correct RapidoILL library path instead of legacy INNReach path

## [0.9.5] - 2025-09-05

### Added
- [#97] Implemented item_recalled backend method with proper Client library support and LenderActions integration
- [#97] Added RECALL circLastState handling: no-op for lender side, transitions to B_ITEM_RECALLED status for borrower side
- [#104] Added t::lib::Mocks::Rapido module for standardized plugin testing following Koha's mocking patterns

### Removed
- [#103] Removed invalid 'claimed returned' flow from both lender and borrower sides including O_ITEM_CLAIMED_RETURNED and B_ITEM_CLAIMED_RETURNED statuses and claims_returned method

## [0.9.4] - 2025-09-04

### Changed
- [#94] Wrapped all LenderActions methods in try/catch blocks for consistent exception handling and error capture
- [#94] Wrapped all BorrowerActions methods in try/catch blocks for consistent exception handling and error capture
- [#94] Improved error safety across cancel_request, item_shipped, and final_checkin methods following process_renewal_decision pattern
- [#94] Enhanced exception handling for borrower_receive_unshipped, item_in_transit, borrower_cancel, and borrower_renew methods
- [#94] Fixed Try::Tiny import in BorrowerActions to properly include catch and try functions
- [#93] Refactored Backend->cancel_request() to delegate business logic to LenderActions->cancel_request() following established architectural pattern
- [#90] Renamed LenderActions->process_renewal_decision() to renewal_request() for consistency with other method naming patterns
- [#90] Consolidated Lender_renewal.t into Lender.t as renewal() tests subtest using t::lib::Mocks::Rapido for standardized testing
- [#95] Refactored Backend->item_shipped() to delegate business logic to LenderActions->item_shipped() following established architectural pattern
- [#96] Refactored Backend->item_checkin() to delegate business logic to LenderActions->final_checkin() following established architectural pattern
- [#98] Refactored Backend->item_received() to delegate business logic to BorrowerActions->item_received() following established architectural pattern
- [#98] Updated task_queue_daemon.pl b_item_received handler to delegate to BorrowerActions->item_received() eliminating code duplication
- [#99] Refactored Backend->return_uncirculated() to delegate business logic to BorrowerActions->return_uncirculated() following established architectural pattern
- [#100] Updated APIController.pm to use standard Koha logging and exception handling methods instead of legacy InnReach references
- [#101] Updated template HTML element IDs from innreach_* to rapido_* for consistency with plugin branding

### Added
- [#98] Added BorrowerActions->item_received() method with proper client_options support and exception handling
- [#99] Added Client->borrower_return_uncirculated() method for Rapido API endpoint /view/broker/circ/{circId}/returnuncirculated
- [#99] Added BorrowerActions->return_uncirculated() method replicating InnReach logic with Rapido API calls and proper biblio cleanup

### Fixed
- [#93] Enhanced LenderActions->cancel_request() to gracefully handle missing patronName and hold_id attributes with appropriate logging instead of throwing exceptions
- [#102] Fixed incorrect method call pickup_location_to_id() to use correct method name pickup_location_to_library_id()

## [0.9.3] - 2025-09-03

### Removed
- [#93] Removed renewal rejection code path from LenderActions as per Ex Libris announcement that Rapido API does not support rejections
- [#93] Removed renewal rejection tests that were testing unsupported functionality

### Added
- [#92] Added `epoch_to_end_of_day()` helper method for consistent DateTime conversion with end-of-day normalization
- [#92] Comprehensive test coverage for `epoch_to_end_of_day()` method

### Changed
- [#90] Renamed renewal template from `approve_renewal.tt` to `renewal_request.inc` to match backend method naming
- [#90] Improved date handling in renewal requests to use proper DateTime objects instead of raw epoch timestamps
- [#90] Normalized all due dates to 23:59:59 (end of day) for consistency with Koha's date handling expectations
- [#90] Enhanced error handling in renewal template with specific error messages for different failure conditions
- [#90] Integrated proper flatpickr date picker following Koha's standard implementation patterns
- [#90] Used native JavaScript DOMContentLoaded instead of jQuery for better template insertion compatibility
- [#92] Refactored epoch timestamp conversions in renewal request handling to use new helper method
- [#92] Simplified date normalization code by centralizing end-of-day logic
- [#93] Wrapped `process_renewal_decision` method in try/catch block for proper error handling and exception capture
- [#93] Improved performance by using `$self->{pod}` instead of `get_req_pod($req)` call
- [#93] Enhanced test approach to directly test LenderActions methods instead of going through backend layer
- [#93] Simplified test setup by using real test data (checkouts, items) instead of complex mocking
- [#93] Used `skip_api_request` client option in tests instead of mocking API calls

### Fixed
- [#90] Fixed renewal request template to properly display borrower's requested due date
- [#90] Disabled renewal rejection button with explanatory tooltip (API does not support rejection)
- [#90] Applied Koha coding standards using official tidy.pl script for consistent code formatting

## [0.9.2] - 2025-09-02

### Added
- [#90] Lender side renewal handling with `lender_renew` method in RapidoILL::Client
- [#90] Comprehensive test coverage for `lender_renew` method in Client.t
- [#90] Moved renewal backend tests to LenderActions.t as proper subtest organization

### Fixed
- [#91] Fixed incorrect method call in `renewal_request` backend method
- [#90] Improved backend test structure and code organization
- Fixed UTF-8 double-encoding issue in RapidoILL::Client that caused corrupted characters (e.g., "FilosofÃ­a" instead of "Filosofía")
- Added proper UTF-8 encoding support to bootstrap_rapido_testing.pl script
- Enhanced mock server with UTF-8 file handling and lender renewal endpoints
- Fixed lastCircState mapping in mock server to use correct field instead of circStatus
- Added comprehensive mocking to renewal backend tests to eliminate dependency on running mock server

## [0.9.1] - 2025-09-01

### Fixed
- [#88] Add utf8 pragma to sync_requests.pl for proper Unicode character display

## [0.9.0] - 2025-09-01

### Added
- [#61] Borrower renewal lifecycle handling in sync_requests.pl
- [#61] Renewal rejection detection and due date restoration from prevDueDateTime attribute
- [#61] Staff notification system via 'renewal_rejected' attribute with timestamp
- [#61] Checkout not found warnings for both renewal approval and rejection scenarios

### Enhanced
- [#87] Comprehensive test coverage for add_or_update_attributes() method including SQL injection protection, transaction rollback behavior, and SQL function value handling
- [#88] Add state parameter to sync_circ_requests() method with fallback to default states ['ACTIVE', 'COMPLETED', 'CANCELED', 'CREATED']
- [#88] Add --state command line parameter to sync_requests.pl script for filtering circulation requests by state

## [0.8.3] - 2025-09-01

### Fixed
- [#86] CRITICAL: Token persistence now properly JSON-encodes data before database storage (was storing Perl hash references)
- [#86] Improved DEBUG logging to show useful request headers instead of redundant URL information

## [0.8.2] - 2025-09-01

### Added
- [#86] OAuth2 token persistence to database using plugin->store_data() for reduced API calls across script runs
- [#86] Database access optimization for long-running processes (task_queue_daemon.pl) - tokens loaded once per process lifetime
- [#86] Pod-specific token caching with automatic cleanup and multi-pod isolation support
- [#86] Comprehensive test coverage for token persistence and database optimization scenarios

### Changed
- [#86] APIHttpClient constructor now requires 'pod' parameter for multi-pod token isolation
- [#86] get_http_client() method updated to pass pod parameter to APIHttpClient constructor

## [0.8.1] - 2025-09-01

### Fixed
- [#61] Fix database migration to safely handle existing 'renewal' actions during upgrade to 0.8.0

## [0.8.0] - 2025-09-01

### Added
- [#61] Added `get_checkout` method to retrieve linked Koha::Checkout object from ILL requests
- [#61] Store prevDueDateTime before updating due_date in borrower_renew for renewal rejection handling

### Changed
- [#61] Refactor manual checkout searches to use get_checkout method
- [#61] Harmonize task types: rename 'renewal' action to 'b_item_renewal' for consistency with borrower action naming pattern
- [#61] Update task_queue_daemon.pl to use 'b_item_renewal' action type and rename renewal() function to b_item_renewal()

### Fixed
- [#61] Update checkout date_due when OWNER_RENEW is received with new dueDateTime
- [#61] Safe migration of existing 'renewal' task queue actions to 'b_item_renewal' during upgrade

## [0.7.8] - 2025-08-27

### Added
- [#83] Added `decoded_payload` method to RapidoILL::QueuedTask for JSON-decoding payload attribute
- [#83] Overloaded `store` method in RapidoILL::QueuedTask to automatically JSON-encode payload references
- [#83] Added ILL renewal system with B_ITEM_RENEWAL_REQUESTED status and borrower_renew action
- [#83] Added renewal task queue processing with structured payload support
- [#83] Added BORROWER_RENEW to Borrower ActionHandler no-op status list
- [#83] Added comprehensive tests for renewal status handling (BORROWER_RENEW no-op and OWNER_RENEW actionable)

### Fixed
- [#84] Added PATRON_HOLD to no-op status list to prevent UnhandledException errors

### Changed
- [#84] Refactored both ActionHandlers to use no-op status list instead of empty methods for better maintainability

## [0.7.7] - 2025-08-27

### Fixed
- [#82] Added missing BORROWING_SITE_CANCEL action handler to prevent UnhandledException errors
- [#82] BORROWING_SITE_CANCEL now properly sets request status to O_ITEM_CANCELLED and cancels associated holds

## [0.7.6] - 2025-08-27

### Enhanced
- [#81] Improved RequestFailed exception error messages with detailed HTTP information for better debugging

### Fixed
- [#81] RequestFailed exceptions now show HTTP status codes, messages, and response bodies instead of memory addresses

## [0.7.5] - 2025-08-27

### Fixed
- [#78] QueuedTask retry method now handles both string and reference errors correctly for test compatibility

## [0.7.3] - 2025-08-27

### Enhanced
- [#77] Deferred OAuth2 token refresh for improved startup performance and error handling
- [#77] APIHttpClient constructor now succeeds immediately without network calls
- [#77] OAuth2 tokens acquired on-demand during first request instead of eagerly during construction
- [#77] Enhanced logging with contextual messages for token acquisition vs refresh scenarios
- [#78] Improved daemon performance by maintaining HTTP client cache across task batches
- [#78] Reduced OAuth2 API calls through proper token reuse (10-minute token lifespan)

### Fixed
- [#77] Authentication errors now occur during first request rather than during object construction
- [#77] Improved resilience against network issues during plugin initialization
- [#78] OAuth2 tokens now properly reused between task batches in daemon script
- [#78] JSON encoding error in QueuedTask retry method causing stuck retry loops
- [#78] Daemon script creating unnecessary plugin instances, breaking HTTP client cache

## [0.7.2] - 2025-08-27

### Fixed
- [#76] Complete interface coverage for Koha::Logger categories (opac, intranet, commandline, cron)
- [#76] Log format standardized to match Koha's standard format: `[%d] [%p] %m %l%n`
- [#76] Added troubleshooting guide for logging configuration issues

### Enhanced
- [#76] Comprehensive log4perl.conf configuration covering all execution contexts
- [#76] Documentation updated with complete interface-prefixed category examples

## [0.7.0] - 2025-08-26

### Changed
- [#75] **BREAKING**: Replaced custom debug_mode and debug_requests configuration with native log4perl integration
- [#75] Logging verbosity now controlled exclusively through Koha's log4perl.conf configuration
- [#75] Simplified plugin configuration by removing debug-related parameters
- [#76] **BREAKING**: Split logging into three separate log files for better operational monitoring

### Enhanced  
- [#75] Implemented conditional logging: brief error messages in production (INFO level), detailed HTTP debugging in debug mode (DEBUG level)
- [#75] Added business context parameters to all HTTP operations for improved traceability
- [#75] Optimized logging architecture to eliminate redundant messages between controller and HTTP client layers
- [#76] Implemented three dedicated logger categories:
  - `rapidoill` - General plugin operations (rapidoill.log)
  - `rapidoill.api` - External API calls to Rapido ILL servers (rapidoill-api.log)  
  - `rapidoill.daemon` - Task queue daemon processing (rapidoill-daemon.log)

### Removed
- [#75] Custom debug_mode() method and debug_requests parameter from plugin configuration
- [#75] All debug-related configuration options from documentation and example configs

### Migration Guide
- Remove `debug_mode` and `debug_requests` from your plugin configuration YAML
- Update log4perl.conf to configure three separate log files:
  ```perl
  # General plugin logging
  log4perl.logger.rapidoill = INFO, RAPIDOILL
  
  # API communication logging  
  log4perl.logger.rapidoill.api = DEBUG, RAPIDOILL_API
  
  # Task queue daemon logging
  log4perl.logger.rapidoill.daemon = INFO, RAPIDOILL_DAEMON
  ```
- Configure separate appenders for each log file (see README.md for complete configuration)

## [0.6.0] - 2025-08-26

### Enhanced
- [#75] HTTP logging improvements across all APIHttpClient methods - added detailed response content and headers in debug mode, context parameter support for business operation identification, and hybrid logging architecture to eliminate duplication

### Added
- [#75] Complete test coverage for all HTTP verb methods (POST, PUT, GET, DELETE, refresh_token) with proper LWP::UserAgent mocking and logger verification - 79 test assertions covering various HTTP status codes and context parameter functionality

### Fixed
- [#74] Added missing template files for Backend.pm error handling (borrower_cancel.inc, item_received.inc, item_in_transit.inc)

## [0.5.4] - 2025-08-26

### Fixed
- [#69] Fixed borrower_cancel method in Backend.pm to use correct BorrowerActions class (corrected fix - previous fix in v0.5.3 was incomplete)
- [#73] Standardize exception throwing patterns across codebase - use proper field-based format for MissingParameter and BadParameter exceptions

## [0.5.3] - 2025-08-26

### Changed
- [#70] Disable nightly agencies syncing - commented out cronjob_nightly hook
- [#71] Silence specific redefinition warnings for koha_objects_class and koha_object_class methods in schema result classes

### Fixed
- [#69] Fixed borrower_cancel method in Backend.pm calling wrong handler causing "unblessed reference" error in production
- [#72] Remove vulnerable node-datetime dependency from build process - replaced with built-in Node.js Date functionality

## [0.5.1] - 2025-08-26

### Changed
- [#67] Do not set interface in Koha::Logger->get()

## [0.5.0] - 2025-08-26

### Changed
- [#67] Replaced rapido_warn() with proper Koha::Logger integration for consistent logging
- [#68] Standardized Backend Actions method signatures to consistent `method($req, $params)` pattern
- [#68] Enhanced LenderActions methods to support optional `$params` with `client_options` passthrough
- [#68] Simplified BorrowerActions methods from hashref-first to request-first parameter approach
- [#68] All Backend Actions methods now return `$self` for method chaining support

### Removed
- [#67] Deprecated rapido_warn() method in favor of proper Koha logger

### Testing
- [#67] Updated test mocks to use logger instead of deprecated rapido_warn
- [#68] Replaced plugin mocking with real plugin instances to eliminate "Un-mocked method" warnings
- [#68] Updated all Backend Actions tests to use new standardized method signatures
- [#68] Replaced local redefinitions with Test::MockModule for cleaner test mocking
- [#68] Enhanced Backend Actions tests to verify API client method calls and client_options passthrough
- [#68] Added comprehensive verification of API client integration in all Backend Actions tests

### Documentation
- [#68] Added Backend Actions method patterns section to DEVELOPMENT.md
- [#68] Documented standardized method signatures and client_options usage
- [#68] Added migration guide from old patterns to new standardized approach

## [0.4.0] - 2025-08-22

### Added
- [#65] Complete ActionHandler system for circulation action processing
- RapidoILL::ActionHandler::Borrower class for borrower-side circulation workflows
- RapidoILL::ActionHandler::Lender class for lender-side circulation workflows
- Plugin integration methods: get_borrower_action_handler, get_lender_action_handler, get_action_handler
- Unified get_action_handler interface with perspective parameter ('borrower' or 'lender')
- Comprehensive test coverage for all ActionHandler classes and plugin integration
- Parameter pattern documentation in DEVELOPMENT.md for consistent API design
- POD documentation for all ActionHandler methods and plugin integration
- [#62] Due date setting from dueDateTime epoch in ITEM_SHIPPED messages
- [#66] Comprehensive documentation for ILL request status setting workaround (Bug #40682)

### Changed
- [#65] sync_circ_requests now uses ActionHandler system instead of legacy action methods
- update_ill_request method refactored with elegant ternary operator chain for perspective determination
- Consistent hashref parameter patterns across all plugin methods with validate_params
- Removed inheritance from ActionHandler classes to eliminate redefinition warnings
- Plugin-level caching for ActionHandler instances for improved performance
- [#62] item_shipped method now sets ILL request due_date from Rapido API dueDateTime field
- [#66] All status() calls now use explicit store() for future-proofing against upstream changes
- [#67] Replaced rapido_warn() with proper Koha::Logger integration for consistent logging

### Fixed
- [#66] ILL request status setting in BorrowerActions.pm (status was being ignored in set() calls)
- [#66] Future-proof all status updates with explicit store() calls for when Bug #40682 is resolved

### Removed
- [#67] Deprecated rapido_warn() method in favor of proper Koha logger

### Architecture
- ActionHandler system provides perspective-based processing (borrower vs lender workflows)
- Real CircAction object handling via TestBuilder integration
- Proper exception handling with RapidoILL::Exception types
- Database transaction support for reliable operations
- Clean separation of concerns between perspective determination and action execution

### Testing
- Unit tests for ActionHandler base class (constructor, parameter validation)
- Integration tests for concrete implementations (Borrower, Lender)
- Database-dependent tests with real CircAction objects
- Plugin accessor method testing with caching verification
- Exception handling validation for missing parameters
- [#62] Comprehensive due_date functionality tests with and without dueDateTime
- [#66] Updated tests to validate explicit store() calls for future-proofing
- [#67] Updated test mocks to use logger instead of deprecated rapido_warn
- Full test suite: 17 files, 99 tests, all passing

## [0.3.15] - 2025-08-20

### Added
- borrower_final_checkin method to handle FINAL_CHECKIN from borrower perspective
- Paper trail functionality in borrower_final_checkin (sets B_ITEM_CHECKED_IN before COMP)
- Paper trail functionality in lender final_checkin (sets O_ITEM_CHECKED_IN before COMP)
- Comprehensive test suite for BorrowerActions and LenderActions backend methods
- Backend test organization with t/RapidoILL/Backend/ directory structure
- Exception handling tests for all 17 RapidoILL exception classes
- Mock Rapido API with configurable scenarios for testing (borrowing, lending, mixed, cancellations)
- GET /scenarios endpoint for programmatic access to available test scenarios
- --list-scenarios CLI parameter for mock API to display available scenarios
- Control endpoints: POST /control/scenario/{name}, POST /control/reset
- Cancellation workflow scenarios: borrowing_cancellation, lending_cancellation, cancellations
- Lender cancel endpoint: POST /view/broker/circ/{circId}/lendercancel

### Fixed
- FINAL_CHECKIN handling in borrowing requests (previously threw UnhandledException)
- Complete borrowing workflow now works end-to-end without exceptions
- BorrowerActions now properly handles FINAL_CHECKIN circulation control

### Testing
- Added t/RapidoILL/Backend/BorrowerActions.t (7 tests) - FINAL_CHECKIN with paper trail validation
- Added t/RapidoILL/Backend/LenderActions.t (3 tests) - FINAL_CHECKIN consistency testing
- Full test suite now includes 15 test files with 81 total tests, all passing
- Comprehensive coverage of borrower_final_checkin method and paper trail functionality

## [0.3.14] - 2025-08-20

### Added
- [#54] Comprehensive unit tests for logger integration
- [#56] Enable IllLog syspref in bootstrap script for proper logging
- [#57] Comprehensive tests for add_or_update_attributes method
- [#58] Rename RapidoILL::OAuth2 to RapidoILL::APIHttpClient for better clarity
- [#59] Improve sync_requests.pl output and use proper logging
- [#60] Reorganize test file structure following Koha conventions
- GitHub release badge and GPL v3 license badge to README
- Comprehensive Exception tests covering all 17 exception classes
- Backend template correspondence tests
- Comprehensive development documentation

### Changed
- Test file organization: method tests now use underscore convention (RapidoILL_method_name.t)
- Separate class tests remain in subdirectories (RapidoILL/ClassName.t)
- Improved logging throughout the codebase with proper Koha::Logger integration
- Enhanced error handling and validation in database operations
- CI schedule changed from daily to twice monthly (1st and 15th of each month)

### Fixed
- [#54] Remove debug output from OAuth2 requests
- [#56] Fix bootstrap script and mock API for complete workflow testing
- [#57] Fix database constraint error in add_or_update_attributes method
- Database constraint validation and error handling improvements

### Documentation
- Updated DEVELOPMENT.md with comprehensive test documentation
- Added backend template test documentation
- Enhanced README with development workflow information
- Documented proper test file organization conventions

## [0.3.13] - 2024-08-13

### Fixed
- [#53] Fix typo in codebase

## [0.3.12] - 2024-08-13

### Fixed
- [#53] Fix database schema: add missing puaAgencyCode column

### Added
- Comprehensive mock Rapido API for development and testing
- Enhanced development documentation in README

### Changed
- Reorganized README structure for better clarity
- Updated GitHub Actions to latest version
- Improved CI to run all tests including subdirectories

---

*Note: This changelog was created retroactively. Future releases will maintain this format from the start.*
