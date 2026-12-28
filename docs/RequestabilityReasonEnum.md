# RequestabilityReasonEnum

Why an asset is or is not requestable for a user. Reasons are evaluated in order; the first that applies is returned. REQUESTABLE means at least one access level can be requested. NO_CONNECTION_USER means the target user has no account on the asset's connection and the connection type requires one (and no user-provisioning strategy can create it).

## Enum

* `ASSET_DELETED` (value: `'ASSET_DELETED'`)

* `REQUESTER_CANNOT_REQUEST_FOR_USER` (value: `'REQUESTER_CANNOT_REQUEST_FOR_USER'`)

* `UNSUPPORTED_ASSET_TYPE` (value: `'UNSUPPORTED_ASSET_TYPE'`)

* `LINKED_GROUP_NOT_REQUESTABLE` (value: `'LINKED_GROUP_NOT_REQUESTABLE'`)

* `CONDITION_SCRIPT_FAILED` (value: `'CONDITION_SCRIPT_FAILED'`)

* `REQUESTS_DISABLED` (value: `'REQUESTS_DISABLED'`)

* `NO_REQUESTABLE_ACCESS_LEVEL` (value: `'NO_REQUESTABLE_ACCESS_LEVEL'`)

* `NO_REQUESTABLE_ITEMS` (value: `'NO_REQUESTABLE_ITEMS'`)

* `NOT_FOUND` (value: `'NOT_FOUND'`)

* `NO_CONNECTION_USER` (value: `'NO_CONNECTION_USER'`)

* `REQUESTABLE` (value: `'REQUESTABLE'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


