# Data Model
The PostgreSQL relational modeling.

## Core Schema

- **Users Map**: Identifies personnel and authentication claims.
- **Roles & Departments**: Determines structural relationships and granular role constraints.
- **Assets**: Physical and soft instances provisioned to Users. Maps to `/api/assets`.
- **Service Requests**: Event queues created when personnel request support.
- **Approval Steps**: Gated gates ensuring a Manager-level user signs off on high-priority requests.
- **Audit Logging**: Immutable. Traps every `entity_id` and mutating action into a `before_json/after_json` mapping for complete history and auditing views.
