# AiToolSighting

# AiToolSighting Object ### Description One AI tool seen with one account on one day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The extension&#39;s id for this tool, account and day, the same each time the day is sent again. Opal keys the day on the person, the tool, the account&#39;s domain and the day, which this id stands for. | [optional] 
**tool** | **str** | The tool&#39;s key in Opal&#39;s catalog of AI tools. | 
**host** | **str** | The page&#39;s host, one of the tool&#39;s own hosts or a subdomain of one. | 
**day** | **str** | The browser&#39;s own calendar day this sighting covers, &#x60;YYYY-MM-DD&#x60;. | 
**first_seen** | **datetime** | The first time the tool was seen on that day. | 
**last_seen** | **datetime** | The latest time the tool was seen on that day. | 
**visits** | **int** | The running total of visits on that day. A later report for the same day replaces the day rather than adding to it, so a report sent again until Opal acknowledges it counts once. | 
**uses** | **int** | The running total of times on that day the browser saw the person send something to the tool (a prompt, a message), counted from the tool&#39;s own send requests, matched on their method and address only. Like &#x60;visits&#x60;, a later report for the day replaces it. A sighting with no uses and no &#x60;account_domain&#x60; shows only that the tool&#39;s site was opened. | [optional] 
**last_used** | **datetime** | The latest time on that day the person sent something to the tool, when &#x60;uses&#x60; is above 0. | [optional] 
**account_domain** | **str** | The email domain of the account signed in to the tool, when the browser could read it. | [optional] 
**plan** | **str** | The tool&#39;s own plan name for that account (free, plus, team, enterprise), when known. | [optional] 
**account_structure** | **str** | ChatGPT&#39;s own word for the account, &#x60;personal&#x60; or &#x60;workspace&#x60;, when known. | [optional] 
**account_hash** | **str** | HMAC-SHA256 of the account&#39;s lower-cased email address under the organization&#39;s &#x60;account_hash_key&#x60;, in hex. It lets Opal recognize one account used by several people without the address ever leaving the browser. | [optional] 
**agent** | [**AiToolSightingAgent**](AiToolSightingAgent.md) |  | [optional] 
**dev_capture** | **Dict[str, object]** | Dev only. What the extension captured about the page (&#x60;url&#x60;, &#x60;title&#x60;, &#x60;text&#x60;, &#x60;prompts&#x60;, &#x60;account_email&#x60;), sent only while client settings say &#x60;dev_capture&#x60;. Opal stores it only when it runs in dev or locally, and drops it everywhere else. | [optional] 

## Example

```python
from opal_security.models.ai_tool_sighting import AiToolSighting

# TODO update the JSON string below
json = "{}"
# create an instance of AiToolSighting from a JSON string
ai_tool_sighting_instance = AiToolSighting.from_json(json)
# print the JSON string representation of the object
print(AiToolSighting.to_json())

# convert the object into a dict
ai_tool_sighting_dict = ai_tool_sighting_instance.to_dict()
# create an instance of AiToolSighting from a dict
ai_tool_sighting_from_dict = AiToolSighting.from_dict(ai_tool_sighting_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


