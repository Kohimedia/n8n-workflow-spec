# Example

Labelled sections: `## Objective`, `## Trigger`, `## Data Contract`, `## Node Specification`, `## Credentials & Permissions`, `## Human Approval Gates`, `## Error Handling`, `## Test Plan`, `## Open Items`.

Worked example (fictional): Bunga Raya Florist in Kuala Lumpur takes orders through a website form, copies them into a sheet by hand, and sends WhatsApp confirmations manually. The spec defines a form trigger, sheet append, draft message, and staff approval before send.

| Step | Node type | Input | Output | Failure handling |
|---|---|---|---|---|
| 1 | Form trigger | Name, phone, item, date | Order payload | Reject incomplete form |
| 2 | Validation | Order payload | Clean record or error | Invalid to review queue |
| 3 | Sheet append | Clean record | Row id | Retry, then dead-letter |
| 4 | Draft message | Clean record | Draft text, not sent | Hold for approval |
| 5 | Human approval | Draft text | Approved or rejected | Stop on rejection |
| 6 | Send via approved channel | Approved text | Delivery status | Retry with cap; notify owner |

Credentials live in the n8n credential store, owned by the client; the spec records only the name and scope. Customer data is redacted in samples. The first build uses a review queue before send.
