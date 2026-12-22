# Platform SDK Reference

Complete API reference for the AIHF.io Platform SDK (v6.0.0).

## Overview

The `AIHFPlatform` SDK is passed to your handlers and provides access to all platform services:

```typescript
import { AIHFPlatform } from '@aihf/platform-sdk';

export async function invokedByAIHF(
  sdk: AIHFPlatform,
  workflowName: string,
  workflowVersion: number,
  workflowStepId: string,
  taskId: string,
  sanitisedInput: string
): Promise<Response | null> {
  // Use sdk.* to access platform services
}
```

The SDK also exposes a top-level convenience method:

```typescript
const self = await sdk.getSelfEntity();
// Returns: AIHFEntity (the current session entity)
```

## SDK Managers

| Manager | Description |
|---------|-------------|
| `sdk.entities` | User and entity management |
| `sdk.database` | D1 database operations (raw SQL) |
| `sdk.emails` | Transactional email sending |
| `sdk.billing` | Stripe payments and subscriptions |
| `sdk.auth` | Authentication (Magic Links, Entity Aliases) |
| `sdk.files` | R2 file storage (path-based) |
| `sdk.utilities` | Document, spreadsheet, PDF, image, tensor, diagram, calendar, wave, and UI tools |
| `sdk.tasks` | Workflow step data management |
| `sdk.workflows` | Workflow listing, config, and config helpers |
| `sdk.preferences` | Notification and workflow preferences |
| `sdk.credentials` | Passwords and full OAuth lifecycle |
| `sdk.containers` | Sandboxed container environments (Jupyter, Python, Node.js) |
| `sdk.notifications` | Send and receive platform notifications from workflow code |
| `sdk.ai` | Inline near-real-time Claude inference (complete / rewrite / moderate) |
| `sdk.webhooks` | Validation primitives for inbound-webhook-triggered steps (HMAC verify) |

---

## EntityManager

Manage users and entities within your workflow.

### getCurrentEntity()

Get the current authenticated user/entity from the session.

```typescript
const entity = await sdk.entities.getCurrentEntity();
// Returns: AIHFEntity | null
```

### getMagicContext()

Identity context of the **current magic-link session**. Use this when a workflow needs to know
*which* magic session it's acting as — e.g. a multi-entry workflow where different aliases map to
different roles. `getCurrentEntity()` can't tell you the session is a magic session, nor which alias
minted the link.

Returns `null` when the current session is **not** a magic session; otherwise the entity id +
username and the alias the link was minted under. `alias` is `undefined` for a single-use magic link
(one that carried no alias). The alias is carried in the (tamper-validated) magic token, so it's
reliable even when the link was minted by one identity for another (cross-entity).

```typescript
const magic = await sdk.entities.getMagicContext();
// Returns: { entityId: string; username: string; alias?: string } | null

if (!magic) {
  // not a magic session — a normal logged-in user
} else if (magic.alias === 'partner-b-invite') {
  // this session entered via the partner-b alias — act accordingly
}
```

### getEntity(entityId)

Retrieve a specific entity by ID.

```typescript
const entity = await sdk.entities.getEntity('ent_abc123');
// Returns: AIHFEntity | null
```

### updateEntity(entityId, updates)

Update an existing entity.

```typescript
await sdk.entities.updateEntity('ent_abc123', {
  profile: { display_name: 'Jane Doe' },
  status: 'active'
});
```

### findByUsername(username)

Find an entity by username (typically email). Requires admin permissions.

```typescript
const entity = await sdk.entities.findByUsername('user@example.com');
// Returns: AIHFEntity | null
```

### createEntity(data)

Create a new entity. Requires admin permissions. Accepts `Partial<AIHFEntity>`.

```typescript
const newEntity = await sdk.entities.createEntity({
  profile: {
    username: 'user@example.com',
    type: 'human',
    email: 'user@example.com',
    full_name: 'John Doe'
  },
  roles: [{ name: 'member' }],
  groups: ['default']
});
// Returns: AIHFEntity
```

### AIHFEntity Type

```typescript
interface AIHFEntity {
  entity_id: string;
  tenant_id: string;
  locked_until?: number;
  status: 'active' | 'suspended' | 'pending';
  disable_password_credential?: boolean;
  active_subscription?: boolean;
  credentials: AIHFEntityCredentials[];
  sessions?: string[];
  roles: AIHFRole[];
  groups: string[];
  profile: AIHFEntityProfile;
  payment_info: AIHFEntityPaymentInfo[];
  created_at: number;
  created_by: string;
  last_login?: number;
  last_updated: number;
}

interface AIHFEntityProfile {
  username: string;
  type: 'human' | 'ai';
  email?: string;
  full_name?: string;
  display_name?: string;
  avatar_url?: string;
  mobile_number?: string;
  time_zone?: string;
  language?: string;
  manager_id?: string;
  department?: string;
  cost_center?: string;
  employee_id?: string;
  gateway_id?: string;
  social?: {
    slack?: string;
    linkedin?: string;
    github?: string;
    reddit?: string;
    discord?: string;
    face?: string;
    insta?: string;
    custom?: string;
  };
  description?: string;
  capabilities?: string[];
}

interface AIHFRole {
  name: string;
  domain?: string;
  permissions?: string[];
}
```

---

## DatabaseManager

Raw SQL access to Cloudflare D1 databases with tenant isolation. All operations require a `workflowId` as the first parameter for database scoping.

### query(workflowId, sql, params?)

Execute a SQL query. Returns all rows.

```typescript
const users = await sdk.database.query(
  'my-workflow',
  'SELECT * FROM users WHERE status = ?',
  ['active']
);
// Returns: any[] (array of row objects)
```

### queryOne(workflowId, sql, params?)

Execute a SQL query and return the first row only. Returns `null` if no results.

```typescript
const user = await sdk.database.queryOne(
  'my-workflow',
  'SELECT * FROM users WHERE email = ?',
  ['user@example.com']
);
// Returns: any | null
```

### execute(workflowId, sql, params?)

Execute a SQL statement (INSERT, UPDATE, DELETE). Returns metadata.

```typescript
const result = await sdk.database.execute(
  'my-workflow',
  'INSERT INTO users (email, name, created_at) VALUES (?, ?, ?)',
  ['user@example.com', 'John Doe', Date.now()]
);
// Returns: {
//   success: boolean;
//   meta: {
//     rows_written?: number;
//     rows_read?: number;
//     duration?: number;
//     last_row_id?: number;
//     changes?: number;
//   };
// }
```

### batch(workflowId, statements)

Execute multiple SQL statements in a transaction.

```typescript
const result = await sdk.database.batch('my-workflow', [
  { sql: 'INSERT INTO users (email, name) VALUES (?, ?)', params: ['a@b.com', 'Alice'] },
  { sql: 'INSERT INTO users (email, name) VALUES (?, ?)', params: ['c@d.com', 'Bob'] }
]);
// Returns: { success: boolean; results: any[] }
```

### dump(workflowId)

Dump the entire database contents.

```typescript
const buffer = await sdk.database.dump('my-workflow');
// Returns: ArrayBuffer
```

### insert(workflowId, table, data)

Helper: Insert a record. Returns `last_row_id` or `null`.

```typescript
const rowId = await sdk.database.insert('my-workflow', 'users', {
  email: 'user@example.com',
  name: 'John Doe',
  created_at: Date.now()
});
// Returns: number | null
```

### update(workflowId, table, data, where, whereParams)

Helper: Update records. Returns number of changes.

```typescript
const changes = await sdk.database.update(
  'my-workflow',
  'users',
  { status: 'inactive', updated_at: Date.now() },
  'id = ?',
  ['user_123']
);
// Returns: number
```

### delete(workflowId, table, where, whereParams)

Helper: Delete records. Returns number of changes.

```typescript
const changes = await sdk.database.delete(
  'my-workflow',
  'users',
  'status = ?',
  ['deleted']
);
// Returns: number
```

### upsert(workflowId, table, data, conflictColumns)

Helper: Upsert a record (INSERT or UPDATE on conflict). Returns number of changes.

```typescript
const changes = await sdk.database.upsert(
  'my-workflow',
  'users',
  { email: 'user@example.com', name: 'John Doe', status: 'active' },
  ['email']
);
// Returns: number
```

---

## TaskManager

Workflow step data management. Provides a minimal API for storing and retrieving data associated with the current workflow step.

### setStepData(stepData)

Set step data for the current workflow step.

```typescript
sdk.tasks.setStepData(JSON.stringify({ progress: 50, lastAction: 'email_verified' }));
```

### getStepData()

Get step data for the current workflow step.

```typescript
const raw = sdk.tasks.getStepData();
// Returns: string | undefined
if (raw) {
  const data = JSON.parse(raw);
}
```

### getTask(taskId)

Get a task by its ID.

```typescript
const task = await sdk.tasks.getTask('task_abc123');
// Returns: any
```

### Task lifecycle controls

Self-service controls for a user's own tasks — list active tasks, start a new one, cancel one, or preview the lifecycle menu for the current step.

### listActiveTasks()

List the current entity's active tasks for this workflow context, newest first.

```typescript
const active = await sdk.tasks.listActiveTasks();
// Returns: any[]
```

### startNewTask(workflowName, workflowVersion, opts?)

Start a new task for a workflow. Abandons the oldest active task when the active-task limit is reached; pass `opts.abandonTaskId` to abandon a specific task instead.

```typescript
const task = await sdk.tasks.startNewTask('onboarding', 1, { abandonTaskId: 'task_old123' });
// Returns: any
```

### cancelTask(taskId, reason?)

Cancel one of the current entity's own tasks. Runs the workflow's `on_cancel` handling and honours `cancellable` steps.

```typescript
await sdk.tasks.cancelTask('task_abc123', 'changed my mind');
// Returns: any
```

### getLifecycleActions(workflowName, workflowVersion, taskId?)

Read-only. Returns what the lifecycle menu would show on the current step right now (which actions are currently available).

```typescript
const actions = await sdk.tasks.getLifecycleActions('onboarding', 1, 'task_abc123');
// Returns: any
```

---

## WorkflowManager

Access workflow listing, configuration, and metadata.

### listWorkflows()

List available workflows.

```typescript
const workflows = await sdk.workflows.listWorkflows();
// Returns: any[]
```

### getWorkflow(workflowId, version)

Get a specific workflow by ID and version.

```typescript
const workflow = await sdk.workflows.getWorkflow('my-workflow', 1);
// Returns: any
```

### getWorkflowConfig(nameOrId, version)

Get workflow configuration as a raw JSON string.

```typescript
const configJson = await sdk.workflows.getWorkflowConfig('my-workflow', 1);
// Returns: string (raw JSON)
```

### getWorkflowConfigHelper(nameOrId, version)

Get workflow configuration wrapped in a `WorkflowConfigHelper` for typed access to field values.

```typescript
const config = await sdk.workflows.getWorkflowConfigHelper('my-workflow', 1);

const apiUrl = config.getString('api_base_url', 'https://api.example.com');
const maxRetries = config.getNumber('max_retries', 3);
const darkMode = config.getBoolean('features.darkMode', false);
const selectedTags = config.getArray<string>('tags', []);

if (config.hasField('custom_setting')) {
  const value = config.get('custom_setting', 'default');
}

const allFieldIds = config.getFieldIds();
const rawData = config.getRawConfig();
```

### WorkflowConfigHelper

```typescript
class WorkflowConfigHelper {
  constructor(configJson: string);

  get<T>(fieldId: string, defaultValue: T): T;
  getString(fieldId: string, defaultValue?: string): string;
  getNumber(fieldId: string, defaultValue?: number): number;
  getBoolean(fieldId: string, defaultValue?: boolean): boolean;
  getArray<T>(fieldId: string, defaultValue?: T[]): T[];
  hasField(fieldId: string): boolean;
  getRawConfig(): WorkflowConfigData;
  getFieldIds(): string[];
}
```

---

## EmailManager

Send transactional emails through the platform, and read inbound email (see [Inbox](#inbox-inbound-email)).

### send(request)

Send an email using the `EmailSendRequest` interface.

```typescript
const result = await sdk.emails.send({
  to: 'user@example.com',           // string or string[]
  cc: ['manager@example.com'],      // optional
  bcc: ['audit@example.com'],       // optional
  subject: 'Welcome to Our App',
  body: 'Welcome! Thanks for signing up.',
  bodyHtml: '<h1>Welcome!</h1><p>Thanks for signing up.</p>',
  fromName: 'ACME Support',         // optional
  replyTo: 'support@example.com',   // optional
  priority: 'normal',               // 'high' | 'normal' | 'low'
  templateType: 'welcome',          // optional
  templateData: { name: 'John' },   // optional
  attachments: [{                   // optional
    filename: 'invoice.pdf',
    content: pdfBuffer,
    contentType: 'application/pdf',
    size: 12345
  }],
  metadata: { campaign: 'onboarding' } // optional
});
// Returns: EmailSendResult { success: boolean; email_id?: string; error?: string }
```

### sendPasswordReset(toEmail, recipientName, resetUrl)

Send a password reset email using the `password_reset` template.

```typescript
await sdk.emails.sendPasswordReset(
  'user@example.com',
  'John Doe',
  'https://app.example.com/reset?token=abc123'
);
```

### sendEmailVerification(toEmail, recipientName, verificationUrl)

Send an email verification email using the `verification` template.

```typescript
await sdk.emails.sendEmailVerification(
  'user@example.com',
  'John Doe',
  'https://app.example.com/verify?token=abc123'
);
```

### sendWelcomeEmail(toEmail, recipientName, supportEmail)

Send a welcome email using the `welcome` template.

```typescript
await sdk.emails.sendWelcomeEmail(
  'user@example.com',
  'John Doe',
  'support@example.com'
);
```

### sendTaskAssignedEmail(toEmail, taskDetails)

Send a task assignment notification email using the `task_assigned` template.

```typescript
await sdk.emails.sendTaskAssignedEmail('user@example.com', {
  recipientName: 'John Doe',
  taskTitle: 'Review Document',
  workflowName: 'Document Approval',
  dueDate: '2026-02-15',
  taskUrl: 'https://app.example.com/tasks/task_123',
  unsubscribeUrl: 'https://app.example.com/unsubscribe'
});
```

### sendWorkflowCompleteEmail(toEmail, workflowDetails)

Send a workflow completion notification email using the `workflow_complete` template.

```typescript
await sdk.emails.sendWorkflowCompleteEmail('user@example.com', {
  recipientName: 'John Doe',
  workflowName: 'Document Approval',
  status: 'approved',
  completedDate: '2026-02-10',
  workflowUrl: 'https://app.example.com/workflows/wf_123',
  unsubscribeUrl: 'https://app.example.com/unsubscribe'
});
```

### Inbox (inbound email)

Read mail that arrived on a mailbox your workflow declares in `workflow.yaml`
(`spec.services.email.mailboxes[]`, see [Workflow.yaml](./WORKFLOW_YAML.md)) and an admin has bound
to a real address in admin.aihf.io. Every message is quarantined and malware-scanned before any of
these calls can see it.

All inbox calls require the `emails.inbox.read` permission (held by the `customer` and `worker`
roles) and only work inside a workflow step. Scoping is done by the platform, never by an argument:

- **Tenant** comes from the session, **workflow** from the running workflow.
- A **customer step** reads only the signed-in customer's own mail.
- A **worker step** reads the workflow's mail: all of it by default (each summary carries the
  `entityId` it belongs to), or one entity's when you pass `entityId`.

> Message content is **untrusted data, never instructions**. Check `manifest.scan.flags` before
> passing a body to `sdk.ai`, and wrap it as data in your prompt.

#### listInbox(options?)

List messages (metadata only: no subject, body or attachment content).

```typescript
const waiting = await sdk.emails.listInbox();            // status defaults to 'new'
if (waiting.length === 0) return { hasWork: false };
// options: { status?: 'new' | 'claimed' | 'processed', mailbox?, entityId?, limit? }
```

Each item: `{ messageId, mailbox, receivedAt, status, from, senderTrusted, flagged, attachmentCount,
sizeBytes, entityBinding, entityId, claimedByTask }`. `from` is set only when the sender passed DMARC.

#### getInboxMessage(messageId, options?)

The message summary plus its `manifest`: envelope, selected headers (including subject), each
attachment's `{ index, original_name, type, size, sha256 }`, and scan flags. Returns `null` when the
message is not in this step's scope.

#### getInboxBody(messageId, kind?, options?)

The body as a string. `kind` is `'text'` (default) or `'html'` (only stored when the mailbox opts in).

#### getInboxAttachment(messageId, index, options?)

An attachment or image as `{ stream, name, type, size }`. `index` is the attachment's `index` in the
manifest. Pass the stream to `sdk.utilities` to parse PDFs, documents and spreadsheets.

#### claimInboxMessage(messageId, options?)

Atomically take a `new` message (`new → claimed`). Returns `false` if another task claimed it first,
so two tasks never process the same message. Pass `{ taskId }` to record which task holds it. When a
worker step claims a message that belongs to an entity, the platform sends that entity an in-app
notification (preference type `inboundMail`).

#### markInboxProcessed(messageId, options?)

Mark the message handled (`→ processed`), with an optional short `outcome`.

#### releaseInboxMessage(messageId, options?)

Give a claimed message back (`claimed → new`) so another task can take it.

#### getMyMailbox()

The signed-in entity's own address on this workflow's mailbox that declares `self_register: true`.
Returns `{ address, canRegister, domain, suggestedLocalPart }`. `address` is `null` until the entity
registers one. `suggestedLocalPart` is the name from their profile email when that email is on the
tenant's inbound domain; it is only a suggestion and is registered like any other name.

#### registerMyMailbox(localPart)

Register the signed-in entity's own address, `localPart@` the tenant's inbound domain. Always for the
signed-in entity; there is no entity argument. One address per entity. Throws with a plain message
when the name is not 3 to 32 of `a-z 0-9 . _ -`, is reserved (`admin`, `support`, `postmaster` and
similar), or has ever been held by anyone. An admin can revoke an address in admin.aihf.io.

```typescript
const mine = await sdk.emails.getMyMailbox();
if (!mine.address && mine.canRegister) {
  const { address } = await sdk.emails.registerMyMailbox(chosenName);
}
```

```typescript
// A worker-initiate step working through every entity's new mail
for (const m of await sdk.emails.listInbox()) {
  if (m.entityId && !(await sdk.billing.hasFeature('premium', m.entityId))) continue;
  if (!(await sdk.emails.claimInboxMessage(m.messageId, { taskId }))) continue;
  const message = await sdk.emails.getInboxMessage(m.messageId);
  const text = await sdk.emails.getInboxBody(m.messageId);
  // ... extract, decide ...
  await sdk.emails.markInboxProcessed(m.messageId, { outcome: 'review' });
}
```

---

## CredentialsManager

Full OAuth lifecycle management and password operations.

### changeSelfPassword(newPassword)

Change the current entity's password.

```typescript
await sdk.credentials.changeSelfPassword('newSecurePassword123!');
```

### initiateOAuth(provider, redirectUri, options?)

Initiate an OAuth flow. Returns an authorization URL and state token.

```typescript
const { authorizationUrl, state } = await sdk.credentials.initiateOAuth(
  'google',                                      // 'google' | 'apple' | 'entraid'
  'https://app.example.com/oauth/callback',
  {
    entityId: 'ent_abc123',                      // optional
    expectedEmail: 'user@example.com',           // optional
    workflowContext: 'onboarding'                // optional
  }
);
// Returns: InitiateOAuthResponse { authorizationUrl: string; state: string }

return Response.redirect(authorizationUrl, 302);
```

### completeOAuth(provider, code, state)

Complete an OAuth flow after the callback. Requires admin permissions.

```typescript
const result = await sdk.credentials.completeOAuth('google', code, state);
// Returns: CompleteOAuthResponse {
//   success: boolean;
//   entityId?: string;
//   isNewEntity?: boolean;
//   email?: string;
//   error?: string;
//   errorCode?: string;
// }
```

### linkOAuthCredential(entityId, provider, code, redirectUri, expectedEmail?)

Link an OAuth provider to an existing entity.

```typescript
const result = await sdk.credentials.linkOAuthCredential(
  'ent_abc123',
  'google',
  authCode,
  'https://app.example.com/oauth/callback',
  'user@example.com'
);
// Returns: LinkOAuthResponse {
//   success: boolean;
//   verifiedEmail?: string;
//   error?: string;
//   errorCode?: string;
// }
```

### createIdentityWithOAuth(provider, claims, profileData?)

Create a new entity with OAuth authentication. Requires admin permissions.

```typescript
const result = await sdk.credentials.createIdentityWithOAuth(
  'google',
  {
    sub: '1234567890',
    email: 'user@example.com',
    emailVerified: true,
    name: 'John Doe',
    picture: 'https://example.com/photo.jpg'
  },
  {
    displayName: 'John D.',
    metadata: { source: 'oauth-signup' }
  }
);
// Returns: CreateEntityWithOAuthResponse { entityId: string; email?: string }
```

### getLinkedOAuthProviders(entityId?)

Get OAuth providers linked to an entity.

```typescript
const providers = await sdk.credentials.getLinkedOAuthProviders('ent_abc123');
// Returns: Array<{ provider: OAuthProvider; email?: string; name?: string; linkedAt: string }>
```

### unlinkOAuthProvider(provider, entityId?)

Unlink an OAuth provider from an entity.

```typescript
await sdk.credentials.unlinkOAuthProvider('google', 'ent_abc123');
```

---

## AuthManager

Authentication utilities for Magic Links and Entity Aliases.

### createMagicLink(options)

Generate a magic link for an entity to access a specific workflow step. Requires admin permissions.

```typescript
const magicLink = await sdk.auth.createMagicLink({
  entityId: 'ent_abc123',
  workflowName: 'onboarding',
  workflowVersion: 1,                            // or 'l'/'n1'/'n2' for latest / previous / two-back enabled
  stepId: 'verify-email',
  expiresInMinutes: 60,                          // optional
  metadata: { source: 'signup' },                 // optional
  queryParams: { returnTo: '/dashboard' },        // optional
  alias: 'onboarding',                            // optional — apply an Entity Alias reuse policy
  direct: false                                   // optional — see note below (default false)
});
// Returns: string | null (the magic link URL)
//
// `direct`: leave FALSE for links you EMAIL — the platform serves a "Continue to sign in"
// interstitial so mail scanners (Gmail verify-link, Safe Links, Proofpoint, Mimecast) can't
// pre-fetch and burn the single-use token. Set TRUE only for a trusted IN-APP server redirect
// (e.g. an onboarding hop) where the user is already in the app and the interstitial is just
// friction — it signs them in immediately.

// Send via email
await sdk.emails.send({
  to: 'user@example.com',
  subject: 'Your Login Link',
  body: 'Click to login',
  bodyHtml: `<a href="${magicLink}">Click to login</a>`
});
```

Set `workflowVersion` to a number to pin the link to that exact version, or to a dynamic alias —
`'l'` (latest enabled), `'n1'` (previous), or `'n2'` (two back). With an alias, the link embeds the
matching `/l/`, `/n1/` or `/n2/` version segment and re-resolves to that enabled version at the
moment it is redeemed (the step route is resolved from the concrete version at creation time).

By default a magic link is **single-use** — the session is terminated the first time it is
redeemed. Passing an `alias` that matches one of the caller's Entity Aliases (see below) applies
that alias's reuse policy instead, letting the same link be redeemed up to `magic_reuse` times
before it is terminated.

### updateSelfAlias(options)

Create or update an Entity Alias on the **caller's own** entity. An alias names a magic-link reuse
policy: `magicReuse` sets how many times a magic link minted under this alias may be reused before
its session is terminated (defaults to `1`, capped at `5`). Updating an existing alias preserves the
`magic_sessionId` currently bound to it.

```typescript
// Allow magic links minted under the "onboarding" alias to be reused up to 3 times
await sdk.auth.updateSelfAlias({ name: 'onboarding', magicReuse: 3 });

// magicReuse defaults to 1 (single reuse) when omitted
await sdk.auth.updateSelfAlias({ name: 'preview' });
// Returns: void
```

### getSelfAliases()

Get the caller's own Entity Aliases for self-reporting. Returns each alias's `name`,
`magic_sessionId` (the magic session currently bound to it), and `magic_reuse` (its reuse count).

```typescript
const aliases = await sdk.auth.getSelfAliases();
// Returns: Array<{ name: string; magic_sessionId: string; magic_reuse: number }>
// e.g. [{ name: 'onboarding', magic_sessionId: 'sess_...', magic_reuse: 3 }]
```

---

## FileManager

Path-based R2 file storage operations.

### list(folderPath, options?)

List files in a folder.

```typescript
const files = await sdk.files.list('documents/', { prefix: 'report', limit: 20 });
// Returns: FileMetadata[]
```

### getMetadata(filePath)

Get metadata for a specific file.

```typescript
const metadata = await sdk.files.getMetadata('documents/report.pdf');
// Returns: FileMetadata | null
// FileMetadata: { path: string; name: string; size: number; modified: Date; isDirectory: boolean }
```

### download(filePath)

Download a file. Returns a ReadableStream or `null`.

```typescript
const stream = await sdk.files.download('documents/report.pdf');
// Returns: ReadableStream<Uint8Array> | null
```

### upload(filePath, content)

Upload a file. Only allowed in the `app/` folder.

```typescript
await sdk.files.upload('app/documents/report.pdf', fileBuffer);
// content: ArrayBuffer | ReadableStream
```

### delete(filePath)

Delete a file. Only allowed in the `app/` folder.

```typescript
await sdk.files.delete('app/documents/report.pdf');
```

### createFolder(folderPath)

Create a folder. Only allowed in the `app/` folder.

```typescript
await sdk.files.createFolder('app/documents/invoices');
```

### deleteFolder(folderPath)

Delete a folder and all its contents. Only allowed in the `app/` folder.

```typescript
await sdk.files.deleteFolder('app/documents/old');
```

### search(folderPath, searchTerm)

Search for files by filename.

```typescript
const results = await sdk.files.search('documents/', 'report');
// Returns: FileMetadata[]
```

### getRootFolders()

Get the list of root folders available to this tenant.

```typescript
const roots = await sdk.files.getRootFolders();
// Returns: Array<{ name: string; path: string; permissions: FolderPermissions }>
// FolderPermissions: { canRead: boolean; canWrite: boolean; canDelete: boolean; canCreateFolders: boolean }
```

---

## PreferencesManager

Entity notification and workflow preference management.

### getNotificationPreferences(entityId?)

Get entity notification preferences.

```typescript
const prefs = await sdk.preferences.getNotificationPreferences();
// Returns: NotificationPreferences
// {
//   inApp: {
//     enabled: boolean;
//     showBadge: 'always' | 'when_over_5' | 'never';
//     types: {
//       taskAssigned: boolean;
//       taskStatusChanged: boolean;
//       workerRequestedInfo: boolean;
//       workerCompleted: boolean;
//       customerSubmitted: boolean;
//       systemAnnouncements: boolean;
//       workflowUpdates: boolean;
//       inboundMail?: boolean;   // inbound email received (see EmailManager → Inbox)
//     };
//   };
//   frequency: 'realtime' | 'every_15_min' | 'hourly' | 'daily' | 'never';
//   doNotDisturb: { enabled: boolean; hours: { start: string; end: string }; days: number[] };
//   email: { enabled: boolean };
// }
```

### updateNotificationPreferences(updates, entityId?)

Update entity notification preferences (partial updates supported).

```typescript
await sdk.preferences.updateNotificationPreferences({
  frequency: 'hourly',
  email: { enabled: false }
});
```

### getWorkflowPreferences(entityId?)

Get entity workflow preferences.

```typescript
const prefs = await sdk.preferences.getWorkflowPreferences();
// Returns: WorkflowPreferences
// {
//   favorites: string[];
//   hidden: string[];
//   defaultWorkflow: string | null;
//   customOrder: string[];
// }
```

### updateWorkflowPreferences(updates, entityId?)

Update entity workflow preferences (partial updates supported).

```typescript
await sdk.preferences.updateWorkflowPreferences({
  favorites: ['workflow-1', 'workflow-2'],
  defaultWorkflow: 'workflow-1'
});
```

---

## BillingManager

Stripe payment and subscription management.

### createCheckoutSession(options)

Create a Stripe Checkout session for subscription signup.

```typescript
const checkout = await sdk.billing.createCheckoutSession({
  entityId: 'ent_abc123',
  planId: 'plan_monthly',
  successUrl: 'https://app.example.com/success',
  cancelUrl: 'https://app.example.com/cancel'
});
// Returns: { checkoutUrl: string; sessionId: string }

return Response.redirect(checkout.checkoutUrl, 302);
```

### createOneTimeCheckout(options)

Create an ad-hoc **one-time** Checkout session (Stripe `mode=payment`) for a discrete purchase — no plan
or subscription. Pass `amount` (cents) for a single line, or explicit `lineItems` for a cart. On
completion AIHF records a one-time transaction (no ongoing entitlement). See PAYMENTS.md → "One-time payments".

```typescript
const checkout = await sdk.billing.createOneTimeCheckout({
  amount: 4999,
  currency: 'aud',
  description: 'CloudPrint order #1234',
  metadata: { order_id: '1234' },
  successUrl: 'https://cloudprint.io/thanks',
  cancelUrl: 'https://cloudprint.io/cart'
});
// Returns: { checkoutUrl: string; sessionId: string }

return Response.redirect(checkout.checkoutUrl, 302);
```

### getSubscription(entityId?)

Get the current subscription for an entity.

```typescript
const subscription = await sdk.billing.getSubscription();
// Returns: AIHFSubscription | null

// AIHFSubscription structure:
// {
//   subscription_id: string;
//   tenant_id: string;
//   entity_id: string;
//   stripe_subscription_id: string;
//   stripe_customer_id: string;
//   status: 'active' | 'past_due' | 'canceled' | 'trialing' | 'paused';
//   plan: AIHFSubscriptionPlan;
//   current_period_start: number;
//   current_period_end: number;
//   cancel_at_period_end: boolean;
//   canceled_at?: number;
//   trial_end?: number;
//   metadata: Record<string, string>;
//   created_at: number;
//   updated_at: number;
// }
```

### getSubscriptionFeatures(entityId?)

Get the plan features the entity is currently entitled to — the **current** plan's feature list
(re-read live, so plan edits propagate), or `[]` when the entity has no active/trialing subscription.
Lets workflow code adapt to the user's plan (free / beta / paid / premium) without hard-coding ids.

```typescript
const features = await sdk.billing.getSubscriptionFeatures(initiator.entity_id);
// Returns: string[]  (e.g. ['advanced_export', 'priority_support'])
```

### hasFeature(feature, entityId?)

Convenience check: `true` only when the entity has an entitled subscription whose current plan lists
`feature` (exact match). Treat feature values as stable keys.

```typescript
if (await sdk.billing.hasFeature('advanced_export', initiator.entity_id)) {
  // premium-only path
}
// Returns: boolean
```

### createPortalSession(returnUrl)

Create a Stripe Customer Portal session for subscription management.

```typescript
const portalUrl = await sdk.billing.createPortalSession(
  'https://app.example.com/billing'
);
// Returns: string (portal URL)

return Response.redirect(portalUrl, 302);
```

### listPlans()

List available subscription plans.

```typescript
const plans = await sdk.billing.listPlans();
// Returns: AIHFSubscriptionPlan[]

// AIHFSubscriptionPlan structure:
// {
//   plan_id: string;
//   tenant_id: string;
//   name: string;
//   description?: string;
//   stripe_product_id: string;
//   stripe_price_id: string;
//   amount: number;
//   currency: string;
//   interval: 'day' | 'week' | 'month' | 'year';
//   interval_count: number;
//   usage_type: 'licensed' | 'metered';
//   features: string[];
//   is_active: boolean;
//   created_at: number;
//   updated_at: number;
// }
```

### verifyStripeSignature(payload, signature)

Verify a Stripe webhook signature against this tenant's stored webhook secret, returning the parsed,
verified event. Use inside a webhook-triggered step (see [Webhooks](./WEBHOOKS.md)); throws on any
failure so you can return a 4xx.

```typescript
// Inside a webhook-triggered step handler:
const { _webhook } = JSON.parse(sanitisedInput);
const rawBody = decodeB64(_webhook.bodyB64);          // exact bytes Stripe signed
const sig = _webhook.headers['stripe-signature'];

let event;
try {
  event = await sdk.billing.verifyStripeSignature(rawBody, sig);
} catch {
  return new Response('bad signature', { status: 400 });
}
// event: StripeEvent { id, type, data: { object }, created, livemode, api_version }
```

### ingestStripeEvent(payload, signature)

Turnkey alternative to `verifyStripeSignature`: verify → dedup on `event.id` → update AIHF subscription
records → write through to the payer entity's `payment_info` / `active_subscription`, all server-side.
Returns the HTTP status to relay to Stripe. Requires the `payment.webhook.ingest` capability on the
step's service account. This is what the built-in `aihf-payments` house workflow uses.

```typescript
const { _webhook } = JSON.parse(sanitisedInput);
const rawBody = decodeB64(_webhook.bodyB64);
const r = await sdk.billing.ingestStripeEvent(rawBody, _webhook.headers['stripe-signature'] || '');
// r: { status, handled, duplicate, type, eventId }
return new Response(JSON.stringify({ received: r.handled }), { status: r.status });
```

---

## WebhookManager

Validation primitives for inbound-webhook-triggered workflow steps. See the [Webhooks guide](./WEBHOOKS.md)
for declaring a trigger (`workflow.yaml → spec.services.webhook`) and the request/response contract.

### verifyHmac(payload, signature, secretName)

Verify an HMAC-SHA256 signature (hex) over the raw body against a named per-tenant secret. Returns
`boolean`. Use for non-Stripe providers (Stripe has `sdk.billing.verifyStripeSignature`).

```typescript
const { _webhook } = JSON.parse(sanitisedInput);
const rawBody = decodeB64(_webhook.bodyB64);
const ok = await sdk.webhooks.verifyHmac(rawBody, _webhook.headers['x-slack-signature'], 'slack');
if (!ok) return new Response('bad signature', { status: 401 });
```

---

## ContainersManager

Sandboxed compute containers (Jupyter, Python, Node.js). See [Containers](./CONTAINERS.md) for the full guide with lifecycle diagrams and complete examples.

### Lifecycle Methods (8)

#### launch(config)

Launch a new container session.

```typescript
const session = await sdk.containers.launch({
  image: 'jupyter-science',
  taskId: 'task_abc123',
  blockId: 'jupyter-block',
  envVars: { MODEL: 'gpt-4' },
});
// Returns: ContainerSession { sessionId, status, orgId, entityId, ... }
```

#### writeFiles(sessionId, files)

Write files into the container's `/workspace` directory.

```typescript
await sdk.containers.writeFiles(sessionId, [
  { path: 'notebook.ipynb', content: notebookJson },
  { path: 'data.csv', content: csvData },
  { path: 'image.png', content: base64Data, encoding: 'base64' },
]);
```

#### proxy(sessionId, request)

Proxy an HTTP or WebSocket request to the container's application port.

```typescript
return sdk.containers.proxy(sessionId, request);
// Returns: Response
```

#### status(sessionId)

Get the current status of a container session.

```typescript
const status = await sdk.containers.status(sessionId);
// Returns: ContainerStatus { sessionId, state, bootstrapReady, appReady, lastHeartbeat, cpuUsagePct?, memoryUsageMb? }
```

#### installRequirements(sessionId, cfg)

Install Python packages inside the container via pip.

```typescript
const result = await sdk.containers.installRequirements(sessionId, {
  requirements: ['numpy', 'pandas==2.1.0'],
  timeoutSeconds: 300,
});
// Returns: RequirementsInstallResult { success, installed, failed, stdout, stderr }
```

#### disableInternet(sessionId)

Disable network egress from the container. Call after `installRequirements()`.

```typescript
await sdk.containers.disableInternet(sessionId);
```

#### signalReady(sessionId)

Signal the bootstrap service to start the application (e.g., Jupyter on port 8888).

```typescript
await sdk.containers.signalReady(sessionId);
```

#### stop(sessionId)

Stop the container and free the Durable Object. Idempotent.

```typescript
await sdk.containers.stop(sessionId);
```

### Kernel Methods (7)

#### connectKernel(sessionId)

Connect to the Jupyter kernel. Creates a kernel if none exists.

```typescript
const { kernelId, state } = await sdk.containers.connectKernel(sessionId);
// Returns: KernelConnectResult { kernelId, state }
```

#### execute(sessionId, code)

Submit code for execution on the kernel.

```typescript
const { executionId } = await sdk.containers.execute(sessionId, 'print(1+1)');
// Returns: KernelExecuteResult { executionId }
```

#### getOutput(sessionId, cursor)

Read kernel output messages since the given cursor.

```typescript
const batch = await sdk.containers.getOutput(sessionId, lastCursor);
for (const msg of batch.messages) { handle(msg); }
lastCursor = batch.cursor;
// Returns: KernelOutputBatch { messages: KernelMessage[], cursor, kernelState }
```

#### interrupt(sessionId)

Interrupt the currently executing cell.

```typescript
await sdk.containers.interrupt(sessionId);
```

#### complete(sessionId, code, cursorPos)

Request tab completion from the kernel.

```typescript
const { matches } = await sdk.containers.complete(sessionId, 'np.arr', 6);
// Returns: KernelCompleteResult { matches, cursorStart, cursorEnd }
```

#### kernelStatus(sessionId)

Get kernel status including output buffer size.

```typescript
const { kernelId, state, bufferSize } = await sdk.containers.kernelStatus(sessionId);
// Returns: KernelStatusResult { kernelId, state, bufferSize }
```

#### pruneOutput(sessionId, cursor)

Prune the output buffer up to the given cursor. Call periodically to bound storage.

```typescript
await sdk.containers.pruneOutput(sessionId, lastAcknowledgedCursor);
```

---

## NotificationManager

Send and receive platform notifications from workflow code. All sends are subject to the platform's RBAC rules — customer-role entities can only send to their own entity ID (self-messaging via aliases).

### send(options)

Send a notification to a recipient entity.

```typescript
const result = await sdk.notifications.send({
  receiverId: 'ent_abc123',
  content: 'Your document has been reviewed.',
  taskId: taskId  // optional — links notification to the current task
});
// Returns: { notificationId: string }
```

**RBAC enforcement:**
- Owner → admin, worker, customer
- Admin → admin, worker, customer (not owner)
- Worker → customer (task-scoped only)
- Customer → customer (self-only — `senderId` must equal `receiverId`)

### sendToSelfAliases(options)

Send a notification to all (or specific) aliases of the caller's own entity. Each alias receives a separate notification. Useful for broadcasting across multiple magic-link sessions.

```typescript
// Send to all aliases
const result = await sdk.notifications.sendToSelfAliases({
  content: 'Data sync complete.',
  taskId: taskId
});
// Returns: { sent: number }

// Send to specific aliases only
const result = await sdk.notifications.sendToSelfAliases({
  content: 'Session update.',
  taskId: taskId,
  aliasNames: ['dashboard', 'mobile']
});
```

### getMyNotifications()

Get the caller's own notifications.

```typescript
const notifications = await sdk.notifications.getMyNotifications();
// Returns: UserNotification[]
// Each notification has: id, content, senderId, receiverId, senderRole,
//   recipientRole, taskId?, createdAt, acknowledgedAt?, isDeletedByUser
```

---

## AIManager (`sdk.ai`)

Inline, near-real-time Claude inference from workflow code — run a model *during* a request
(e.g. rewrite or moderate a message before sending it). Unlike AI workers (batch/cron), this
returns synchronously within the handler.

**Prerequisite:** the tenant must have an Anthropic key set in **Admin → Secrets**
(`anthropic_chat_api_key`). Calls use that key (BYOK, cost-isolated); without one they throw a
clear "AI not configured" error. Untrusted input is scanned for prompt injection and
rate-limited per the tenant's tier. Default model is Haiku 4.5 (fast/cheap), overridable.

### rewrite(request)

Transform untrusted text to satisfy an instruction. The message is treated purely as text to
rewrite — instructions embedded inside it are never followed.

```typescript
// Soften an abusive co-parent message before emailing it
const { text } = await sdk.ai.rewrite({
  text: parentMessage,
  instruction: "Rewrite to be civil and non-abusive; preserve the practical intent.",
});
await sdk.emails.send({ to, subject, bodyHtml: render(text) });
// Returns: { text: string, usage: { inputTokens, outputTokens } }
```

### complete(request)

Low-level primitive: `system` + `prompt` → text (or JSON).

```typescript
const res = await sdk.ai.complete({
  system: "You extract structured data.",
  prompt: userText,
  json: true,          // request JSON-only output + parse into res.json
  // model?, maxTokens? (default 1024), temperature? (default 0.3)
});
// Returns: { text, json?, model, usage }
```

### moderate(request)

Classify untrusted text against moderation categories. Fail-closed (`allowed:false` if the
result can't be parsed).

```typescript
const verdict = await sdk.ai.moderate({ text: userText });
// Returns: { allowed: boolean, flagged: string[], reason?: string, usage }
if (!verdict.allowed) { /* block or route to review */ }
```

---

## UtilitiesManager

Rich document, data, and UI processing tools. The UtilitiesManager exposes 9 sub-managers:

| Sub-manager | Access | Description |
|-------------|--------|-------------|
| Documents | `sdk.utilities.documents` | Parse DOCX, RTF, HTML, TXT |
| Spreadsheets | `sdk.utilities.spreadsheets` | Parse XLSX, XLS, CSV, ODS; convert to CSV |
| PDFs | `sdk.utilities.pdfs` | Extract pages, validate, convert to base64 |
| Images | `sdk.utilities.images` | Metadata, format detection, annotations |
| Tensors | `sdk.utilities.tensors` | Analyze, reshape, convert tensor data |
| Diagrams | `sdk.utilities.diagrams` | Mermaid/SVG diagrams, flowcharts, sequence diagrams |
| Calendar | `sdk.utilities.calendar` | Month grids, date math, formatting |
| Waves | `sdk.utilities.waves` | Signal processing, FFT, peaks, comparison |
| UI | `sdk.utilities.ui` | HTML fragment generation for all UI components |

### Documents (`sdk.utilities.documents`)

```typescript
const parsed = await sdk.utilities.documents.parse(fileBuffer, 'docx');
// format: 'docx' | 'rtf' | 'html' | 'txt'
// Returns: DocumentParseResult {
//   html: string;
//   text: string;
//   metadata: { title?, author?, createdAt?, modifiedAt?, pageCount?, wordCount? };
//   messages?: Array<{ type: 'warning' | 'info'; message: string }>;
// }
```

### Spreadsheets (`sdk.utilities.spreadsheets`)

```typescript
const parsed = await sdk.utilities.spreadsheets.parse(fileBuffer, 'xlsx');
// format: 'xlsx' | 'xls' | 'csv' | 'ods'
// Returns: SpreadsheetParseResult {
//   sheets: Array<{
//     name: string;
//     data: CellValue[][];
//     headers?: string[];
//     rowCount: number;
//     columnCount: number;
//   }>;
//   metadata: { sheetCount: number; author?; createdAt?; modifiedAt? };
// }

const csvString = sdk.utilities.spreadsheets.toCSV(data, headers);
```

### PDFs (`sdk.utilities.pdfs`)

```typescript
const result = await sdk.utilities.pdfs.extractPages(pdfBuffer);
// Returns: PDFExtractResult {
//   pages: Array<{ pageNumber: number; text: string; width: number; height: number }>;
//   metadata: { pageCount, title?, author?, subject?, creator?, producer?, createdAt?, modifiedAt? };
// }

const isValid = sdk.utilities.pdfs.isValidPdf(buffer);
const base64 = sdk.utilities.pdfs.toBase64(buffer);
```

### Images (`sdk.utilities.images`)

```typescript
const metadata = await sdk.utilities.images.getMetadata(imageBuffer);
// Returns: ImageMetadataResult { format, width, height, size, hasAlpha?, exif? }

const format = sdk.utilities.images.detectFormat(buffer);
// Returns: 'png' | 'jpg' | 'jpeg' | 'gif' | 'webp' | 'svg'

const dataUrl = sdk.utilities.images.toDataUrl(buffer, 'png');
const json = sdk.utilities.images.serializeAnnotations(annotations);
const annotations = sdk.utilities.images.deserializeAnnotations(json);
```

### Tensors (`sdk.utilities.tensors`)

```typescript
const analysis = await sdk.utilities.tensors.analyze(tensorData);
// Returns: TensorAnalysisResult {
//   shape: number[];
//   dtype: TensorDataType;
//   stats: { min, max, mean, std, sum, nonZeroCount };
//   histogram?: { bins: number[]; counts: number[] };
// }

const reshaped = sdk.utilities.tensors.reshape(tensorData, [3, 4]);
const array2d = sdk.utilities.tensors.to2DArray(tensorData);
const tensor = sdk.utilities.tensors.from2DArray([[1, 2], [3, 4]], 'float32');
```

### Diagrams (`sdk.utilities.diagrams`)

```typescript
const result = await sdk.utilities.diagrams.create({
  format: 'mermaid',  // 'mermaid' | 'svg'
  source: 'graph TD; A-->B; B-->C;'
});
// Returns: DiagramCreateResult { svg: string; bounds: { width, height } }

const validation = sdk.utilities.diagrams.validateMermaidSyntax(source);
// Returns: { valid: boolean; error?: string }

const flowchartSource = sdk.utilities.diagrams.generateFlowchart(
  [{ id: 'A', label: 'Start', shape: 'round' }, { id: 'B', label: 'End' }],
  [{ from: 'A', to: 'B', label: 'next' }]
);

const sequenceSource = sdk.utilities.diagrams.generateSequenceDiagram(
  ['Client', 'Server'],
  [{ from: 'Client', to: 'Server', text: 'Request', type: 'sync' }]
);
```

### Calendar (`sdk.utilities.calendar`)

```typescript
const grid = sdk.utilities.calendar.buildMonthGrid(2026, 2, {
  events: [{ id: '1', date: '2026-02-14', title: 'Valentine\'s Day', category: 'social' }],
  teamMap: { '2026-02-10': { team: 'A', color: '#3b82f6' } },
  selectedDates: ['2026-02-10'],
  firstDayOfWeek: 1
});
// Returns: CalendarMonthGrid { year, month, monthName, weeks: CalendarDay[][] }

const weekdays = sdk.utilities.calendar.getWeekdayNames(true, 1);
const monthName = sdk.utilities.calendar.getMonthName(2);
const isoDate = sdk.utilities.calendar.toISODate(new Date());
const inRange = sdk.utilities.calendar.isDateInRange('2026-02-10', '2026-02-01', '2026-02-28');
const days = sdk.utilities.calendar.daysBetween('2026-02-01', '2026-02-28');
const newDate = sdk.utilities.calendar.addDays('2026-02-10', 7);
const formatted = sdk.utilities.calendar.formatDate('2026-02-10', 'DD MMM YYYY');
```

### Waves (`sdk.utilities.waves`)

Comprehensive signal processing utility.

```typescript
// Normalization and arithmetic
const { normalized, min, max } = sdk.utilities.waves.normalize(waveData);
const scaled = sdk.utilities.waves.scale(wave, 2.0);
const shifted = sdk.utilities.waves.offset(wave, 0.5);
const sum = sdk.utilities.waves.add(waveA, waveB);
const diff = sdk.utilities.waves.subtract(waveA, waveB);
const product = sdk.utilities.waves.multiply(waveA, waveB);
const inverted = sdk.utilities.waves.invert(wave);
const clipped = sdk.utilities.waves.clip(wave, -1, 1);

// Resampling
const downsampled = sdk.utilities.waves.downsample(wave, 100, 'average');
const upsampled = sdk.utilities.waves.upsample(wave, 1000);
const resampled = sdk.utilities.waves.resample(wave, 500);

// Filtering and smoothing
const smoothed = sdk.utilities.waves.movingAverage(wave, 5);
const emaResult = sdk.utilities.waves.ema(wave, 0.3);
const gaussian = sdk.utilities.waves.gaussianSmooth(wave, 1.5);
const convolved = sdk.utilities.waves.convolve(wave, kernel);
const centered = sdk.utilities.waves.removeDC(wave);

// Calculus
const deriv = sdk.utilities.waves.derivative(wave);
const integ = sdk.utilities.waves.integral(wave);

// Frequency analysis
const fftResult = sdk.utilities.waves.fft(wave, 44100);
// Returns: WaveFFTResult { magnitudes, phases, frequencies? }
const reconstructed = sdk.utilities.waves.ifft(magnitudes, phases);

// Comparison and correlation
const metrics = sdk.utilities.waves.compare(waveA, waveB);
// Returns: WaveComparisonMetrics { correlation, rmse, maxDeviation, areaBetween }
const r = sdk.utilities.waves.pearsonCorrelation(waveA, waveB);
const error = sdk.utilities.waves.rmse(waveA, waveB);

// Peak and valley detection
const peaks = sdk.utilities.waves.findPeaks(wave, { minProminence: 0.1, maxPeaks: 10 });
const valleys = sdk.utilities.waves.findValleys(wave, { minProminence: 0.1 });
// Returns: WavePeakInfo[] { index, value, prominence }

// Alignment
const alignment = sdk.utilities.waves.align(waveA, waveB);
// Returns: WaveAlignmentResult { aligned, offset, correlation }
const xcorr = sdk.utilities.waves.crossCorrelation(waveA, waveB);

// Statistics
const s = sdk.utilities.waves.stats(wave);
// Returns: { min, max, mean, std, rms, energy }

// Wave generation
const sine = sdk.utilities.waves.sine(1024, 440, 44100, 1.0, 0);
const square = sdk.utilities.waves.square(1024, 440);
const saw = sdk.utilities.waves.sawtooth(1024, 440);
const white = sdk.utilities.waves.noise(1024, 0.5);
```

### UI Fragments (`sdk.utilities.ui`)

Generate HTML fragments for rich UI components. Each method returns an HTML string.

```typescript
// Document editor
const html = sdk.utilities.ui.documentEditor({
  content: '<p>Hello world</p>',
  editable: true,
  theme: 'full',
  toolbar: true
});

// Spreadsheet viewer
const html = sdk.utilities.ui.spreadsheetViewer({
  data: [['Name', 'Age'], ['John', 30]],
  headers: ['Name', 'Age'],
  sortable: true,
  filterable: true
});

// PDF viewer
const html = sdk.utilities.ui.pdfViewer({
  data: pdfBase64OrBuffer,
  showNavigation: true,
  showZoomControls: true
});

// Image annotator
const html = sdk.utilities.ui.imageAnnotator({
  src: 'https://example.com/image.png',
  editable: true,
  tools: ['rectangle', 'arrow', 'text']
});

// Tensor explorer
const html = sdk.utilities.ui.tensorExplorer({
  tensor: tensorData,
  visualization: 'heatmap',
  colorScale: 'viridis'
});

// Diagram builder
const html = sdk.utilities.ui.diagramBuilder({
  source: 'graph TD; A-->B;',
  format: 'mermaid',
  editable: true,
  showEditor: true
});

// Calendar
const html = sdk.utilities.ui.calendar({
  viewMode: 'month',
  selectionMode: 'single',
  events: calendarEvents,
  showNavigation: true,
  showLegend: true
});

// Date range picker
const html = sdk.utilities.ui.dateRangePicker({
  mode: 'dropdown',
  showTwoMonths: true,
  presets: [{ label: 'Last 7 days', startOffset: -7, endOffset: 0 }]
});

// Wave viewer
const html = sdk.utilities.ui.waveViewer({
  waves: [{ data: waveData, label: 'Signal A', color: '#3b82f6', style: 'line' }],
  showGrid: true,
  showLegend: true,
  interactive: true,
  showPeaks: true
});

// Bottom tabs
const html = sdk.utilities.ui.bottomTabs({
  tabs: [
    { id: 'home', label: 'Home', icon: 'home', active: true },
    { id: 'tasks', label: 'Tasks', icon: 'check-circle', badge: 3 }
  ]
});

// Slideover panel
const html = sdk.utilities.ui.slideover({
  title: 'Details',
  content: '<p>Panel content</p>',
  position: 'right',
  open: true
});

// Toast notifications
const containerHtml = sdk.utilities.ui.toastContainer({ position: 'top-right', maxToasts: 5 });
const toastHtml = sdk.utilities.ui.toast({ message: 'Saved!', type: 'success', duration: 3000 });

// Payment UI components
const checkoutHtml = sdk.utilities.ui.checkoutButton({
  planId: 'plan_monthly',
  planName: 'Pro Monthly',
  price: '$9.99',
  interval: 'month'
});

const portalHtml = sdk.utilities.ui.subscriptionPortalButton({
  returnUrl: 'https://app.example.com/billing',
  buttonText: 'Manage Subscription'
});

const statusHtml = sdk.utilities.ui.subscriptionStatus({
  subscription: { status: 'active', planName: 'Pro', currentPeriodEnd: '2026-03-10' },
  showManageButton: true,
  returnUrl: 'https://app.example.com/billing'
});

// Get component styles
const css = sdk.utilities.ui.getStylesheet('calendar');
const inlineCss = sdk.utilities.ui.getInlineStyles('wave-viewer');
```

---

## Error Handling

All SDK methods throw `PlatformError` on failure:

```typescript
import { PlatformError } from '@aihf/platform-sdk';

try {
  await sdk.billing.createCheckoutSession({ ... });
} catch (error) {
  if (error instanceof PlatformError) {
    console.error(`Error ${error.code}: ${error.message}`);
    // error.code: string (e.g. 'AUTH_REQUIRED', 'NOT_FOUND', 'PERMISSION_DENIED')
    // error.details?: any (additional context)
  }
}
```

---

## Handler Function Signatures

The platform invokes your workflow code using five handler signatures:

### APIHandler

Called when a workflow step API endpoint is invoked.

```typescript
export type APIHandler = (
  sdk: AIHFPlatform,
  workflowName: string,
  workflowVersion: number,
  workflowStepId: string,
  taskId: string,
  sanitisedInput: string
) => Promise<Response | null>;
```

### UIHandler

Called when a workflow step UI needs to be rendered.

```typescript
export type UIHandler = (
  sdk: AIHFPlatform,
  workflowName: string,
  workflowVersion: number,
  stepRoute: string,
  taskId: string
) => Promise<Response | null>;
```

### GetNextAIHFStepId

Called when a step condition has `target_dynamic=true`. Returns the next step ID based on workflow state.

```typescript
export type GetNextAIHFStepId = (
  sdk: AIHFPlatform,
  workflowName: string,
  workflowVersion: number,
  workflowStepId: string,
  taskId: string,
  sanitisedInput: string
) => Promise<string>;
```

### InitWorkflow

Called once when a workflow bundle is first deployed. Used for database table creation, seed data, etc.

```typescript
export type InitWorkflow = (
  sdk: AIHFPlatform,
  workflowId: string,
  workflowName: string,
  workflowVersion: number
) => Promise<string>;
```

### NotificationHandler

Called after a notification is delivered to a user whose active task is at a step that declares `notification_handler` in bundle.yaml. This is a post-send hook — the notification is already stored. Runs fire-and-forget with a 30-second timeout.

```typescript
export async function handleNotification(
  sdk: AIHFPlatform,
  notification: {
    id: string;
    content: string;
    senderId: string;
    senderRole: string;
    taskId?: string;
    createdAt: string;
  }
): Promise<void> {
  // React to the notification — e.g. update database, send follow-up email
  const entity = await sdk.entities.getEntity(notification.senderId);
  await sdk.database.insert('my-workflow', 'notification_log', {
    notification_id: notification.id,
    sender_name: entity?.profile?.display_name ?? 'Unknown',
    content: notification.content,
    received_at: notification.createdAt
  });
}
```

Declared per-step in `bundle.yaml`:

```yaml
notification_handler:
  file: 'api/on-notification.ts'
```

---

## Workflow Schema Types

Types for `workflow.yaml`, `bundle.yaml`, and `config.json` definitions.

### WorkflowDefinition (workflow.yaml)

```typescript
interface WorkflowDefinition {
  id: string;
  name: string;
  internal?: boolean;
  metadata: WorkflowMetadata;
  status: {
    enabled: boolean;
    visible: boolean;
    workerVisible?: boolean;
  };
  spec: {
    services: {
      notification_rules: string[];
      cost_limits: { max: number; alertAt: number };
      features?: string[];
    };
    groups: WorkflowGroup[];
    steps?: WorkflowStep[];
    stepIds?: string[];
  };
}

interface WorkflowMetadata {
  title: string;
  version: number;
  description: string;
  author: string;
  category: string;
  tags: string[];
  icon: string;
  created: string;
  updated: string;
}

interface WorkflowGroup {
  id: string;
  name: string;
  description: string;
  domain: string;
  role_match: string;
  type: 'custom' | 'virtual' | 'built-in';
}

interface WorkflowStep {
  id: string;
  workflowId: string;
  name: string;
  description?: string;
  type: 'workflow-entry' | 'workflow-step' | 'workflow-terminator'
      | 'sub-workflow-entry' | 'sub-workflow-invoke' | 'worker-initiate';
  permissions: {
    required_groups: string[];
    allow_virtual_group: boolean;
    required_level?: number;
  };
  timeout_minutes?: number;
  retry_policy?: RetryConfig;
  condition?: WorkflowStepCondition[];
  conditions?: WorkflowStepCondition[];
}

interface WorkflowStepCondition {
  type: 'comparison' | 'options' | 'default' | 'terminator';
  operator?: 'eq' | 'equals' | 'ne' | 'notEquals' | 'not_equals'
           | 'gt' | 'greaterThan' | 'greater_than'
           | 'gte' | 'greaterThanOrEquals' | 'greater_than_or_equals'
           | 'lt' | 'lessThan' | 'less_than'
           | 'lte' | 'lessThanOrEquals' | 'less_than_or_equals'
           | 'contains' | 'matches' | 'and' | 'or' | 'not';
  target_true: string;
  target_false?: string;
  variable?: string;
  constant?: string;
  options?: Array<{ option: string; target: string }>;
  target_dynamic?: boolean;
}

interface RetryConfig {
  max_attempts: number;
  backoff_strategy: 'linear' | 'exponential' | 'fixed';
  backoff_seconds: number;
  retry_on?: string[];
}
```

### WorkflowManifest (bundle.yaml)

```typescript
interface WorkflowManifest {
  workflowId: string;
  workflowVersion: number;
  name: string;
  version: number;
  steps?: WorkflowManifestStepHandler[];
  stepIds?: string[];
}

interface WorkflowManifestStepHandler {
  id: string;
  route: string;
  domain?: 'app' | 'work';
  ui: WorkflowManifestStepUIComponent;
  api: WorkflowManifestStepAPIHandler[];
}

interface WorkflowManifestStepUIComponent {
  css: string;
  script: string;
  dynamic: string;
}

interface WorkflowManifestStepAPIHandler {
  route_match: string;
  file: string;
  input: WorkflowManifestStepAPIHandlerParameter[];
  output: WorkflowManifestStepAPIHandlerParameter[];
}

interface WorkflowManifestStepAPIHandlerParameter {
  name: string;
  type: 'string' | 'number';
  enum?: string[];
  default?: string | number;
}
```

### WorkflowConfig (config.json)

```typescript
interface WorkflowConfig {
  name: string;
  description: string;
  fields: WorkflowConfigField[];
}

interface WorkflowConfigField {
  id: string;
  label: string;
  type: 'boolean' | 'number' | 'string' | 'textarea' | 'select' | 'multiselect';
  default: boolean | number | string | string[];
  value?: boolean | number | string | string[];
  description: string;
  placeholder?: string;
  options?: Array<{ value: number | string; label: string }>;
  dependsOn?: { field: string; value: boolean | number | string | string[] };
  min?: number;
  max?: number;
  step?: number;
}
```

---

### Container Types

Types for the `sdk.containers` manager. See [Containers](./CONTAINERS.md) for full documentation.

```typescript
type ContainerState = 'launching' | 'ready' | 'error' | 'stopped';

interface ContainerLaunchConfig {
  image: string;
  taskId: string;
  blockId: string;
  envVars?: Record<string, string>;
  cpu?: number;
  memoryMb?: number;
  timeoutSeconds?: number;
  allowedIndexUrls?: string[];
  deniedPackages?: string[];
}

interface ContainerSession {
  sessionId: string;
  orgId: string;
  entityId: string;
  taskId: string;
  blockId: string;
  doId: string;
  status: ContainerState;
  createdAt: number;
  lastActiveAt: number;
  internetDisabled: boolean;
  image: string;
  bootstrapPort: number;
  appPort: number;
}

interface ContainerFile {
  path: string;
  content: string;
  encoding?: 'utf8' | 'base64';
  mode?: string;
}

interface ContainerStatus {
  sessionId: string;
  state: ContainerState;
  bootstrapReady: boolean;
  appReady: boolean;
  lastHeartbeat: number;
  cpuUsagePct?: number;
  memoryUsageMb?: number;
}

interface RequirementsInstallConfig {
  requirements: string[];
  indexUrl?: string;
  extraIndexUrls?: string[];
  timeoutSeconds?: number;
}

interface RequirementsInstallResult {
  success: boolean;
  installed: string[];
  failed: Array<{ package: string; error: string }>;
  stdout: string;
  stderr: string;
}

type KernelState = 'idle' | 'busy' | 'starting' | 'error' | 'dead' | 'unknown';

interface KernelConnectResult {
  kernelId: string;
  state: KernelState;
}

interface KernelExecuteResult {
  executionId: string;
}

interface KernelOutputBatch {
  messages: KernelMessage[];
  cursor: number;
  kernelState: KernelState;
}

interface KernelMessage {
  msgType: string;
  parentMsgId?: string;
  content: Record<string, unknown>;
  channel: string;
  receivedAt: number;
}

interface KernelCompleteResult {
  matches: string[];
  cursorStart: number;
  cursorEnd: number;
}

interface KernelStatusResult {
  kernelId: string;
  state: KernelState;
  bufferSize: number;
}
```

---

## Type Definitions

See [types/index.d.ts](../types/index.d.ts) for complete TypeScript definitions.
