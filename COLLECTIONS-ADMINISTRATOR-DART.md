# Collections Administrator's DART Runbook

Use this desktop workflow to create a collection from source files and add
content later. The Collections Administrator runs DART and controls the
authoritative core metadata CSV; Collection Managers supply content and
metadata and review results. Agree on who may edit the core and when.

## Coordinate Through OneDrive

1. Agree on a shared OneDrive or SharePoint location, access permissions,
   batch names, and a way to announce handoffs. Managers need permission to
   contribute and review; the administrator needs **Edit** access to the
   project folder and core CSV. Confirm that shared files appear in the web
   view. A OneDrive shortcut alone does not grant edit permission.
2. Sync the shared folders to the administrator's computer using **Add
   shortcut to OneDrive** or **Sync**, not both for the same folder. Make
   required files available offline and wait for download and sync to finish.
   In DART, select local synced paths, not web URLs.
3. Use a separate working/outputs folder for each collection. Keep its core
   CSV in an agreed, writable location; the inputs may be elsewhere. DART
   creates `.DART-working-directory` inside the working folder for settings,
   identifier mappings, exports, and backups. Preserve it; do not edit it
   manually or commit its settings or credentials to Git.
4. **Take turns.** OneDrive is not a DART lock. No one should edit the core
   CSV while DART is comparing or merging it, or run DART/save settings in
   the same project concurrently. At every handoff, the previous person
   closes the file or finishes DART work, waits for sync, and tells the next
   person it is ready. Stop and resolve sync errors or conflict copies before
   continuing; do not assume the newest-looking copy is correct.

See [Working With OneDrive and DART](./Working-With-OneDrive.md) for sync,
permissions, and collection-site linking details.

## Establish a New Collection

1. **Agree on the collection and its content.** With the manager, choose a
   stable Collection ID and gather source files, descriptive metadata, and
   rights/access decisions. Consult SHOW's
   [Creating a New Collection (Overlay Model)](https://github.com/Digital-Grinnell/SHOW/blob/main/docs/DG-documents/Creating%20a%20New%20Collection%20%28Overlay%20Model%29.md)
   before choosing the ID. It must align with the SHOW collection slug and
   Azure asset path and must remain stable once IDs are assigned.
2. **Prepare the shared workspace.** Create the collection's working folder
   in the writable synced location. Create the core CSV using the **Create a
   New Core Metadata CSV** section below before configuring DART.
3. **Organize the inputs before analysis.** Have the manager finish supplying
   the batch and metadata, then hand it off after sync. Decide which files are
   standalone and which belong to compounds. For a folder scan, the default
   setting makes each immediate input subfolder a compound and files directly
   in the input folder standalone. Review the numbered-sequence nesting
   setting too. See [Organizing Digital Assets for DART](./DIGITAL_ASSET_ORGANIZATION.md).
4. **Configure DART.** Select the collection's **Working/Outputs Folder
   first**, then open **App Settings**. Set **Collection ID**, **Core
   Metadata CSV** to the actual local path of the authoritative core. If it
   is in OneDrive, select that path, not a SHOW symbolic link: merging would
   replace the link. Set the intended grouping options and the Azure
   connection string and blob path for the
   collection. The blob path must contain `/objs/`; its collection directory
   should match the ID. Review media restrictions and the archive-only
   threshold; leave Azure overwrite off unless replacement is intended. If
   using private filename prefixes, check the core CSV location requirements
   in [Function 2](./FUNCTION_2_EXPORT_CSV.md#private-compound-children).
   Save settings, verify the displayed paths, then select the **Inputs Folder**.
   See [App Settings](./APP_SETTINGS.md).
5. **Run and review the batch** using the next section. Then coordinate with
   the manager to complete and review descriptive metadata in the core.
   Wait for sync before each person takes their turn.
6. **Build, review, and publish separately.** A DART merge does not create or
   publish the collection site. Follow the SHOW guide to configure, build, and
   preview the collection and obtain publication approval. If SHOW uses a
   local link to the OneDrive core, do not commit that link; follow the Mac
   workflow when coordinating Git operations or restoring the original CSV.
   Verify the authoritative file before each later update.

## Create a New Core Metadata CSV

Complete these steps once for a genuinely new collection, before running DART.
The examples use the collection ID `my-collection` and title `My Collection`;
replace both consistently with the approved ID and title. Use a Mac with a
local SHOW checkout and its required Ruby environment.

1. In Terminal, go to the SHOW checkout and preview the initializer:

   ```sh
   cd "$HOME/GitHub/SHOW"
   ruby scripts/initialize_collection.rb --slug my-collection --title 'My Collection'
   ```

   If SHOW is elsewhere, use its actual local path instead. Review the
   proposed files and catalog changes: for a new collection, expect a draft
   catalog entry with search disabled and a header-only core CSV. If the
   collection or destination already exists, or the preview is unexpected,
   stop and reconcile it; do not overwrite existing metadata.
2. Apply the same plan by repeating the command with `--apply`:

   ```sh
   ruby scripts/initialize_collection.rb --slug my-collection --title 'My Collection' --apply
   ```

   SHOW creates `collections/my-collection/_data/my-collection.csv` with the
   template's headers and no data rows, along with the collection configuration
   and notes. Confirm the CSV exists and contains headers including `objectid`
   and `original_file_name`, but no sample records. The initializer also
   updates the local SHOW catalog; it does not upload or publish anything.
   Never use the reserved `collection-template.csv` as the merge target.
3. If OneDrive will hold the authoritative core, first sync an approved,
   writable OneDrive folder, make it available offline, and stop previews and
   editors. Find its local path in Finder. The commands below copy the newly
   initialized CSV to an **empty** destination, preserve the SHOW original
   as a backup, and make SHOW read the OneDrive file through a symbolic link.
   Replace the example OneDrive folder path and collection ID:

   ```sh
   CORE="collections/my-collection/_data/my-collection.csv"
   ONEDRIVE_DIR="/absolute/path/to/OneDrive/my-collection"
   ONEDRIVE_CSV="$ONEDRIVE_DIR/my-collection.csv"
   BACKUP="$HOME/my-collection.csv.show-original"
   if [ -f "$CORE" ] && [ ! -L "$CORE" ] && [ -d "$ONEDRIVE_DIR" ] && \
      [ ! -e "$ONEDRIVE_CSV" ] && [ ! -L "$ONEDRIVE_CSV" ] && \
      [ ! -e "$BACKUP" ] && [ ! -L "$BACKUP" ]; then
     cp -n "$CORE" "$ONEDRIVE_CSV" && cmp -s "$CORE" "$ONEDRIVE_CSV" && \
       mv "$CORE" "$BACKUP" && ln -s "$ONEDRIVE_CSV" "$CORE"
   else
     echo "Stopped: check the CSV, OneDrive folder, destination, and backup paths."
   fi
   ```

   If a command fails or either destination already exists, stop and reconcile
   the files before continuing; the original may already be at the backup
   path. Do not overwrite either copy. Verify the link and its contents:

   ```sh
   ls -l "$CORE"
   readlink "$CORE"
   test -r "$CORE" && cmp -s "$CORE" "$ONEDRIVE_CSV" && echo "Linked CSV is readable"
   ```

   Wait for OneDrive sync and confirm the CSV appears in the shared web view.
   Use the **actual OneDrive CSV path** in DART, not the SHOW link. Do not
   commit the link or restore the backup over newer OneDrive edits. If the
   core will remain in SHOW instead, use its regular CSV path in DART.
4. Return to **Establish a New Collection**, select the collection's working
   folder, and configure its core CSV path in App Settings. The core is the
   source of truth; DART adds approved records through Function 4.

## Run a Batch

Select each function in the **Functions** dropdown and wait for it to finish
before starting the next. Keep the same inputs and grouping settings throughout.

1. **Function 1 — Analyze Digital Assets.** Select the intended files or
   leave **Files Selection** empty to scan the Inputs Folder recursively.
   Selected files use filename-based grouping, not subdirectory grouping.
   Review counts, new/reused IDs, and compound relationships. Choose **Close**
   to accept and save the mappings; **Cancel** discards the latest analysis.
2. **Function 2 — Export Assets to CSV and Azure.** Run the export and wait
   for completion. Review the results and log for upload errors. DART creates
   a timestamped export in `.DART-working-directory`; it generates technical
   fields but ordinary descriptive fields may still need metadata.
3. **Function 3 — Generate Derivatives for CSV and Azure.** With Azure
   configured and sources accessible, generate small images and thumbnails.
   Check its results and log for skipped files or failures, and note the
   resulting `DART_export_with_derivatives_...csv`.
4. **Function 4 — Compare and Merge CSV Files.** Confirm the configured core
   is the baseline. In the selection dialog choose the export for this batch,
   normally the Function 3 derivative export, rather than assuming the
   suggested newest file is correct. Review added records, compound families,
   field changes, metadata gaps, and any column differences. Missing records
   in a batch export are not deletions. Select only approved changes and click
   **Merge Selected**; DART makes a timestamped backup first. If the core
   changes after comparison, run Function 4 again before merging.
5. **Verify and hand off.** Check the updated core, counts, IDs, links, and
   merge/log warnings. Record the batch and unresolved issues, wait for
   OneDrive sync, and notify the manager that metadata review can begin.
   After their edits, wait for their handoff and sync before resuming.

The default 50 MB archive-only threshold excludes larger image, PDF, audio,
and video originals from Azure; **Restrict Audio and Video** can exclude all
audio and video. Review the archive-only manifest and access implications.
The manifest is **not a backup**: keep those originals accessible and backed
up until safely preserved. See [Function 2](./FUNCTION_2_EXPORT_CSV.md).

## Add Content to an Existing Collection

1. Have the manager place a clearly identified new batch and its metadata in
   the agreed shared location, then hand it off after sync. Do not treat
   previously processed assets as new merely because they appear elsewhere.
2. Select the **existing collection's** working folder first. Verify its
   saved Collection ID, authoritative core CSV, Azure path, and grouping
   settings; do not start a fresh project or replace the core with a template.
   Select the new batch as inputs and run the [batch steps](#run-a-batch).
3. Preserve existing source paths, filenames, and the working folder's ID
   mappings. Mappings use full local paths, so moving or renaming files, or
   using another computer's different path, can lead to different IDs.
   Stop and investigate unexpected new IDs or matches before merging.
   When adding to an existing compound, also review the parent and child
   relationships carefully before accepting changes.
4. After the merge and sync, coordinate the manager's metadata review, then
   rebuild and preview the SHOW collection and follow its separate publication
   process. Restart a running preview after CSV edits; the watcher may not
   notice an external file replacement.

For detailed review and recovery guidance, see
[Function 1](./FUNCTION_1_ANALYZE_ASSETS.md),
[Function 3](./FUNCTION_3_GENERATE_DERIVATIVES.md), and
[Function 4](./FUNCTION_4_COMPARE_MERGE_CSV.md).
