https://github.com/dk4time/sist-springboot-28


[ProjectAssignmentTrackingSystem_CollectionDiagram.zip](https://github.com/user-attachments/files/35971490/ProjectAssignmentTrackingSystem_CollectionDiagram.zip)
[project_assignment_tracking_system_collections_diagram.md](https://github.com/user-attachments/files/36196107/project_assignment_tracking_system_collections_diagram.md)
# Collections and Relations (FSD-33: Project Assignment Tracking System)

The **Project Assignment Tracking System (FSD-33)** stores its persistent data across **4 collections** (3 core collections and 1 optional audit log collection). This document outlines each collection's schema, indexing strategy, cardinality relations, and the denormalization decisions made to enforce strict non-overlapping developer timelines.

| Collection | Type | Role in the System | What it holds |
| --- | --- | --- | --- |
| `users` | Core | Authentication & RBAC Accounts | User profiles, credentials, active status, and `MANAGER` / `DEVELOPER` roles (JWT subject) |
| `projects` | Core | Project Timeline Bounds | Project titles, descriptions, status (`PLANNED`, `ACTIVE`, `DONE`), and start/end dates |
| `assignments` | Core | Junction & Timeline Enforcement | Maps `DEVELOPER` users to `projects`, syncing project dates for conflict detection |
| `assignment_logs` | Optional | Audit Trail | Append-only record of successful assignments and `CONFLICT_REJECTED` overlap attempts |

## Why each collection exists

Each collection serves a distinct responsibility in enforcing Role-Based Access Control (RBAC) and timeline integrity.

| Collection | Why it exists (its job) | Without it | Written when | Read when |
| --- | --- | --- | --- | --- |
| `users` | Knows **who** can authenticate, what **role** (`MANAGER` or `DEVELOPER`) they hold, and whether their account is active. | No login, no JWT subject, and no way to distinguish managers from developers. | User registration; profile or role updates | Login; every API request (JWT middleware validation); selecting developers or managers |
| `projects` | Defines the **work initiatives** and their authoritative **timeline bounds** (`startDate` and `endDate`). | Managers have nothing to create, schedule, or assign developers to. | Manager creates or updates a project | Project dashboards, timeline views, and when syncing dates to new assignments |
| `assignments` | Acts as the **core junction** linking developers to projects while enforcing **non-overlapping timelines**. | Developers could be double-booked across overlapping project dates, or multi-collection joins would be required for every conflict check. | Manager assigns a developer to a project; status changes (`ACTIVE`, `COMPLETED`, `REVOKED`) | Before every new assignment (HTTP `409 Conflict` overlap check); developer/manager schedules |
| `assignment_logs` | Provides a **traceable audit trail** of assignment actions and rejected scheduling conflicts. | Rejected overlap attempts (`CONFLICT_REJECTED`) would leave no record for debugging or compliance. | Every assignment attempt (both `ASSIGNED` and `CONFLICT_REJECTED`) | Audit reviews and conflict troubleshooting |

## The diagram

**How to read it**

* A **box** represents a MongoDB collection (`users`, `projects`, `assignments`, `assignment_logs`) with its fields, data types, keys, and constraints.
* A **dashed line** (`- - -`) means **reference**: a field stores an `ObjectId` pointing to a document in another collection.
* The symbols at the line ends denote cardinality: `||` means **one and only one** (parent entity), and `o<` means **zero or many** (`0..*` child records).
* **Key & Index notation:**
  * `PK` = Primary Key (`_id`)
  * `UQ` = Unique Index (`email`)
  * `FK` = Foreign Key Reference (`ObjectId` pointing to `users._id` or `projects._id`)
  * `IDX` = Query / Compound Index (`role`, `startDate`, `endDate`, and compound developer timeline index)

![Uploading 33 collection diagram.svg…]()
<img width="1320" height="820" alt="Code_Generated_Image" src="https://github.com/user-attachments/assets/3d246193-8eb2-4212-b082-5887748ceb73" />

![FSD-33: Project Assignment Tracking System — Database Collection Schema](ProjectAssignmentTrackingSystem_CollectionDiagram.svg)

The picture above is the file [ProjectAssignmentTrackingSystem_CollectionDiagram.svg](ProjectAssignmentTrackingSystem_CollectionDiagram.svg) next to this page. Open it on its own and zoom in to read the field names; it works in any browser or image viewer.

## Every relation, one row each

**Type** is read from left to right in the **Relation** column (`1:M` = one-to-many, `M:M` = many-to-many).

| # | Relation | Type | Field | Kind | Count | Notes / Constraints |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `users` → `projects` (creator) | **1:M** (`1 : 0..*`) | `projects.createdBy` | Reference (`ObjectId`) | 1 manager creates 0..many projects; each project has 1 creator | Restricted to users with `role: "MANAGER"` |
| 2 | `users` → `assignments` (assignee) | **1:M** (`1 : 0..*`) | `assignments.developerId` | Reference (`ObjectId`) | 1 developer has 0..many assignments over non-overlapping dates | Restricted to users with `role: "DEVELOPER"` |
| 3 | `users` → `assignments` (assigner) | **1:M** (`1 : 0..*`) | `assignments.assignedBy` | Reference (`ObjectId`) | 1 manager performs 0..many assignments | Restricted to users with `role: "MANAGER"` |
| 4 | `projects` → `assignments` | **1:M** (`1 : 0..*`) | `assignments.projectId` | Reference (`ObjectId`) | 1 project has 0..many developer assignments | Required reference to `projects._id` |
| 5 | `users` ↔ `projects` (staffing) | **M:M** | Through `assignments` (`developerId` + `projectId`) | Separate junction collection | Many developers work on many projects across different dates | Modeled as a separate collection rather than an embedded array so timelines can be indexed and queried atomically |
| 6 | `users` → `assignment_logs` | **1:M** (`1 : 0..*`) | `assignment_logs.actorId` | Reference (`ObjectId`) | 1 actor generates 0..many log entries | Tracks the user initiating the assignment action |

## Schema Design & Indexing Decisions

| Design Choice | Implementation | Why |
| --- | --- | --- |
| **Separate `assignments` junction collection** | Links `projects` and `users` via `projectId` and `developerId` instead of embedding arrays inside `projects` or `users`. | Keeps parent documents bounded, tracks assignment-specific lifecycle (`ACTIVE`, `COMPLETED`, `REVOKED`), and allows direct querying by either `developerId` or `projectId`. |
| **Denormalized `startDate` & `endDate` on `assignments`** | `startDate` and `endDate` are copied (synced) from `projects` onto `assignments` upon creation. | Enables single-collection atomic conflict checks without performing a `$lookup` join against `projects` every time a manager assigns a developer. |
| **Compound Index on `assignments`** | `{ developerId: 1, startDate: 1, endDate: 1 }` | Optimizes the range query used to detect overlapping `ACTIVE` assignments for a specific developer. |
| **Separate `assignment_logs` collection** | Standalone append-only collection recording `ASSIGNED` and `CONFLICT_REJECTED` events. | Failed/rejected assignments do not create documents in `assignments`, so a separate log collection is required to audit conflict rejections. |
| **Credential & RBAC projection** | `passwordHash` uses `select: false`; JWT carries `{ userId, role }`. | Prevents accidental exposure of bcrypt hashes in API responses while allowing middleware to enforce `MANAGER` vs `DEVELOPER` access. |

## Critical Business Rule: Non-Overlapping Assignment Validation

Before inserting a new document into `assignments`, the backend executes an overlap check against existing `ACTIVE` assignments for the target `developerId`. Two date ranges overlap (inclusive of boundary dates) if the existing assignment starts on or before the new end date **and** ends on or after the new start date:

```js
const conflict = await db.assignments.findOne({
  developerId: targetDeveloperId,
  status: "ACTIVE",
  startDate: { $lte: newEndDate },
  endDate: { $gte: newStartDate }
});

if (conflict) {
  // Reject request with HTTP 409 Conflict
  // Optionally log action: "CONFLICT_REJECTED" in assignment_logs
}
```

* **Inclusive Boundary Rule:** If an existing assignment ends on `2026-05-10` and a new assignment starts on `2026-05-10`, the query matches and rejects the assignment (`HTTP 409 Conflict`).
* **Status Filtering:** Only assignments with `status: "ACTIVE"` block new bookings; `COMPLETED` or `REVOKED` assignments do not trigger a conflict.
