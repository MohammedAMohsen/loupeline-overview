# Tenant isolation

Every agency lives in the same database and the same tables. A query that forgets the agency condition, or an ID changed in a URL, could expose one agency's designs to another. Being careful in REST views is not enough: work enters the system through many doors — WebSockets, Celery tasks, management commands, the demo. So isolation is enforced in layers, and each layer still holds if the one above it fails.

## Options considered

| Option | Verdict |
|---|---|
| A database per agency | Strongest isolation, but migrations, backups and cost multiply with every agency |
| A schema per agency | Migrations repeat per agency, and `search_path` is a setting, not a lock |
| **Shared tables with `workspace_id`** | **Chosen** |

For the platform owner and cross-agency jobs, two shortcuts were rejected: switching RLS off in code when needed, and an exception inside the policy itself ("…or if the request comes from the platform owner") — one wrong setting would open everything. Instead, a **third database role** was created that has no privileges at all on content tables.

## The layers

1. **Every tenant table carries `workspace_id` itself**, even when it could reach the agency through a parent row. The RLS policy is then the same single line on every table, and indexes start with `workspace_id`.
2. **Composite foreign keys.** Every foreign key from one tenant table to another is `(workspace_id, id)`, so a comment in agency A cannot point to a version in agency B even if the code is wrong. Django's ORM does not support composite foreign keys, so the model keeps a normal `ForeignKey` and the composite constraint is added next to it in the same migration. **A test walks every model** and fails, naming the field, if a cross-tenant foreign key is missing its composite constraint.
3. **The code filters explicitly.** The current agency comes from the server — a member's membership or a guest's session — never from the request body. Every queryset filters by it visibly in the view. An ID from another agency returns **404, not 403**, so the caller cannot even learn that it exists.
4. **Row-Level Security with `FORCE`**, under three roles:

   | Role | Owns tables? | Used for | Bypasses RLS? |
   |---|---|---|---|
   | owner | yes | migrations only | no (because of `FORCE`) |
   | app | no | every request, WebSocket and Celery task | **no** |
   | platform | no | the owner's dashboard and daily subscription jobs | yes — but it has **no privileges on content tables** |

5. **The agency is set per transaction.** Each request, task or connection sets the current agency inside its own transaction before touching tenant data; a row outside that agency is invisible to the database itself.

## Narrower privileges where they matter

- The **platform role** reads billing data across agencies for the owner's dashboard and the daily subscription jobs, but it has no privileges on agency content. A test lists its privileges and fails if it gains one that is not on a short, written allow-list.
- The **app role** has no `DELETE` on the file tables; deleting a file goes through a single controlled function, so a bug in a view cannot remove design files.
- What a finished **approval certificate** says cannot be edited: a database trigger refuses the change. The public certificate registry is never deleted, so a certificate stays verifiable even after its agency is gone.
- One user table serves every agency, so there is **no public profile and no people search**: a search across all accounts would let one agency find the people of another. Profile pictures are stored under random names, so a file name (often an email address) never reaches another agency's clients.

## How it is verified

- **Composite keys:** a test walks every model and fails, naming the field, if a cross-tenant foreign key is missing its composite constraint.
- **Policies:** a guard reads every RLS policy in the database and fails, naming it, if any policy could write or change a row of another agency.
- **Fail closed:** a test covers every tenant table: with no agency set for the transaction, access fails instead of falling back to all rows.
- **No leftovers:** a database connection never carries the agency of a previous request.
- **Endpoints:** every new endpoint is attacked with the relevant scenarios from a list of eight in the architecture; objects of another agency answer 404. A suspended member gets 404 on every path inside the agency — the list of paths is read from the URL configuration itself, so new endpoints are covered automatically.
- **Deletion:** a guard checks that deleting an agency removes its rows from every tenant table, and background jobs write nothing for an agency that is being deleted at the same moment.
- **Mutation testing:** removing an explicit filter must make a test fail. Where a mutation survives because RLS still blocks the row, that is recorded as the second layer doing its job.
