# AgentActivityOpalReportedGit

# AgentActivityOpalReportedGit Object ### Description The git context of the folder a session started in, as Opal's hook kit reads it on a `SessionStart`. Opal uses it to work out what the session is for (intent-based access control): a ticket key in the branch, the worktree's name or recent commit subjects, and the repository the session works in. Every field is optional and unverified, and a ticket key is only ever used when the ticket is assigned to the person behind the session.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**branch** | **str** | The checked-out branch, such as &#x60;jordan/bill-482-dupe-invoices&#x60;. | [optional] 
**remote** | **str** | The &#x60;origin&#x60; remote as host and path, with any user, password, port and &#x60;.git&#x60; removed, such as &#x60;github.com/acme/billing-service&#x60;. | [optional] 
**worktree** | **str** | The name of the working tree&#39;s top folder. | [optional] 
**commit_ticket_keys** | **List[str]** | Ticket keys such as &#x60;BILL-482&#x60; found in the subjects of the branch&#39;s last ten commits. The subjects themselves are never sent. | [optional] 

## Example

```python
from opal_security.models.agent_activity_opal_reported_git import AgentActivityOpalReportedGit

# TODO update the JSON string below
json = "{}"
# create an instance of AgentActivityOpalReportedGit from a JSON string
agent_activity_opal_reported_git_instance = AgentActivityOpalReportedGit.from_json(json)
# print the JSON string representation of the object
print(AgentActivityOpalReportedGit.to_json())

# convert the object into a dict
agent_activity_opal_reported_git_dict = agent_activity_opal_reported_git_instance.to_dict()
# create an instance of AgentActivityOpalReportedGit from a dict
agent_activity_opal_reported_git_from_dict = AgentActivityOpalReportedGit.from_dict(agent_activity_opal_reported_git_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


