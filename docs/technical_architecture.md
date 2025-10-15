# Technical Architecture Proposal

## High-Level Components
- **Frontend (React/Next.js)**
  - UI components for tree visualization, bug tracker, code editor.
  - State management with Zustand or Redux Toolkit to synchronize tree state, selections, and locks.
  - Websocket client for real-time collaboration updates.
- **Backend (NestJS/Node.js)**
  - REST + Websocket API for projects, trees, bug groups, code notes, exports.
  - Authentication/authorization middleware (JWT + refresh tokens, optional SSO integration).
- **Database (PostgreSQL)**
  - Stores projects, tree nodes, bug groups, code note versions, user accounts, locks, activity logs.
- **Object Storage (S3 compatible)**
  - Persists exported files, attachments, code note assets.
- **Background Workers (BullMQ/Redis)**
  - Processes heavy tasks: import zipped project structures, generate exports, diff snapshots, send notifications.

## Data Model Sketch
- `users`: id, name, email, role, locale.
- `projects`: id, name, description, owner_id, settings.
- `tree_snapshots`: id, project_id, label, description, created_at, created_by.
- `tree_nodes`: id, snapshot_id, parent_id, type (folder/file), name, path, locked_by, locked_at.
- `bug_groups`: id, project_id, title, description, severity, status, assignee_id.
- `bug_group_nodes`: bug_group_id, node_id.
- `code_notes`: id, project_id, title, locked_by, locked_at.
- `code_note_versions`: id, note_id, version, content, created_by, created_at, locked (bool).
- `exports`: id, project_id, name, file_url, created_at.
- `activity_logs`: id, project_id, actor_id, action_type, payload.

## Tree Synchronization
- Client maintains optimistic updates for node edits.
- Backend enforces constraints: unique sibling names, lock checks, bug group references.
- Websocket broadcasts `tree.update`, `lock.toggle`, `bug_group.update`, `code_note.version` events.

## File/Folder Locking
1. Client toggles lock -> API call `POST /nodes/{id}/lock`.
2. Backend verifies permissions and updates `locked_by`, `locked_at`.
3. Websocket event notifies other clients; UI updates icon and disables edit controls.
4. Unlock uses audit log entry capturing user and reason.

## Bug Tracker Workflow
- Bug groups maintain status values (New, In Progress, Blocked, Resolved, Archived).
- Each group has checklist of linked nodes; resolution requires all nodes verified.
- Integrate with code editor by referencing note versions in bug group detail.

## Code Editor Versioning
- Use ProseMirror/TipTap or Monaco Editor with custom version history panel.
- Version metadata includes diff preview (computed via backend worker).
- Locking a version prevents modifications; unlocking requires admin override.

## Export Engine
- Export service reads selected node IDs, resolves paths, attaches metadata (bug group IDs, lock state), outputs `.txt` file stored in S3.
- Users can schedule recurring exports (daily/weekly) to email or Slack webhook.

## Deployment Topology
- Frontend static assets served via CDN.
- Backend deployed on containerized environment (Docker + Kubernetes) on hosting treetool.io.vn.
- PostgreSQL managed service (e.g., Timescale Cloud) with daily backups.
- Redis for caching, websockets, and worker queue.
- Centralized logging via ELK stack or Datadog; metrics via Prometheus + Grafana.

## Security Considerations
- Enforce HTTPS, secure cookies, content security policy.
- Rate limit API endpoints to prevent abuse.
- Implement audit logs for lock/unlock, bug group edits, exports.
- Allow IP allowlist for enterprise teams.

## Scalability & Availability
- Horizontal scale backend pods; autoscaling triggers on CPU/Websocket connections.
- Use read replicas for PostgreSQL if needed.
- Queue-based retries for background tasks.
- Graceful degradation: if realtime channel fails, fallback to polling.

