# Functional Specification

## Core Navigation
- **Project Switcher** in the header lets users select or create a project. Projects store metadata (name, description, tags) and persist directory tree snapshots and code notes.
- The **Tree Canvas** displays the hierarchical structure. Users can add folders/files via contextual + button, drag-and-drop to reorganize, and view metadata badges (locked, part of bug group, selected for export).

## Tree Lifecycle
1. **Create Tree Snapshot** – Users press the `+` button in the empty canvas to start building a new tree manually or by importing from a zipped project export.
2. **Persist Snapshot** – Save current tree state with version label, optional notes, and timestamp. Each snapshot links to bug groups and code editor versions.
3. **Edit Tree** – Modify node names, change parent folder, or attach metadata (lock state, tags). Editing is disabled if the node is locked.
4. **Delete Nodes** – Remove files/folders; confirmation modal warns if removal affects bug groups or code snippets.

## Multi-Project Storage
- Projects are stored on the hosting backend keyed by workspace ID.
- Users can maintain multiple active projects. Each project references:
  - Tree snapshots (with diff history)
  - Bug tracker groups
  - Code editor notebooks
  - Export presets

## Selection and Export
- Users can multi-select files/folders via checkboxes or shift-click.
- Selection toolbar offers export to `.txt`, including metadata such as relative path and latest bug group.
- Export history is saved per project to allow quick re-download.

## Locking Mechanism
- Lock toggles appear on each node. Locked nodes display a lock icon and disable editing and deletion.
- Team members attempting to change locked content receive a tooltip with the locking user and reason.
- Admin users can override locks with audit trail entries.

## Bug Tracker Integration
- Users create **Bug Groups** by selecting nodes and assigning to a named bug cluster.
- Each bug group stores: ID, name, description, severity, status, assigned members, linked tree nodes, and related code notes.
- Bug groups support comment threads and an activity timeline for debugging progress.
- Tree nodes show badges for belonging to bug groups; clicking badge opens bug detail pane.

## Code Editor Vault
- Embedded markdown/code editor allows storing relevant snippets per bug or module.
- Versioning: each note has versions with diff view and ability to lock/unlock edits.
- Users can link editor versions to specific tree nodes and bug groups.
- Supports syntax highlighting, attachments (images/logs), and export to Markdown/PDF.

## Collaboration Features
- User roles: Admin, Editor, Viewer.
- Real-time presence indicators for collaborative editing (websocket updates).
- Notifications for changes to locked files, new bug groups, and code note version updates.

## Hosting & Deployment
- Deployable on treetool.io.vn with dedicated backend service.
- Supports single sign-on and role-based access control.
- Data stored in managed database (PostgreSQL) with S3-compatible object storage for attachments.

## Accessibility & Internationalization
- Interface adheres to WCAG 2.1 AA, keyboard navigable.
- Supports Vietnamese and English locales with i18n infrastructure.

