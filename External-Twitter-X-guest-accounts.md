**This procedure allows to add Twitter/X guest accounts that have been created externally.**

# Create Twitter/X guest accounts
Reference: [Nitter Guest Accounts creation](https://github.com/zedeus/nitter/wiki/Guest-Account-Branch-Deployment#guest-accounts)

Reference: [GeographicCone's comment](https://github.com/j-fbriere/squawker/issues/151#issuecomment-1890502909)

This is a shell script that creates a new guest account via Tor running on localhost and that outputs the new guest account information into a JSON format ready to by imported into Squawker:

````shell
#!/bin/sh

agent="TwitterAndroid/10.10.0"
api_url="https://api.twitter.com/1.1"
api_url_activate="${api_url}/guest/activate.json"
api_url_flow="${api_url}/onboarding/task.json?flow_name=welcome"
api_url_task="${api_url}/onboarding/task.json"
auth_token="AAAAAAAAAAAAAAAAAAAAAFXzAwAAAAAAMHCxpeSDG1gLNLghVe8d74hl6k4%3DRUMF4xAQLsbeBhTSRrCiQpJtxoGWeyHrDb5te2jpGskWDFW82F"
params="-A \"${agent}\" -s -x socks5://127.0.0.1:9150/ -XPOST"

guest_token=`curl ${params} "${api_url_activate}" \
    -H "Authorization: Bearer ${auth_token}" \
    | jq -r .guest_token`

flow_token=`curl ${params} "${api_url_flow}" \
    -H "Authorization: Bearer ${auth_token}" \
    -H "Content-Type: application/json" \
    -H "X-Guest-Token: ${guest_token}" \
    -d '{"flow_token":null,"input_flow_data":{"flow_context":{"start_location":{"location":"splash_screen"}}}}' \
    | jq -r .flow_token`

curl ${params} "${api_url_task}" \
    -H "Authorization: Bearer ${auth_token}" \
    -H "Content-Type: application/json" \
    -H "X-Guest-Token: ${guest_token}" \
    -d "{\"flow_token\":\"${flow_token}\",\"subtask_inputs\":[{\"open_link\":{\"link\":\"next_link\"},\"subtask_id\":\"NextTaskOpenLink\"}]}" \
    | jq -c -r ".subtasks[0]|if(.open_account) then {guestAccounts: [{id_str: .open_account.user.id_str, screen_name: .open_account.user.screen_name, oauth_token: .open_account.oauth_token, oauth_token_secret: .open_account.oauth_token_secret, created_at: \"`date '+%Y-%m-%dT%H:%M:%S.000'`\"}]} else empty end"
````
The information outputted should look like (formatted for clarity):
````
{
  "guestAccounts": [
    {
      "id_str": "...",
      "screen_name": "...",
      "oauth_token": "...",
      "oauth_token_secret": "...",
      "created_at": "yyyy-MM-ddTHH:mm:ss.000"
    }
  ]
}
````

# Import Twitter/X guest accounts into Squawker

A JSON file with the guest accounts information must be available on the device.
This file must have the following format, with with or more guest accounts information:
````
{
  "guestAccounts": [
    {
      "id_str": "...",
      "screen_name": "...",
      "oauth_token": "...",
      "oauth_token_secret": "...",
      "created_at": "yyyy-MM-ddTHH:mm:ss.000"
    },
    {
      "id_str": "...",
      "screen_name": "...",
      "oauth_token": "...",
      "oauth_token_secret": "...",
      "created_at": "yyyy-MM-ddTHH:mm:ss.000"
    },
    ...
  ]
}
````
The only mandatory fields per guest account information are **oauth_token** and **oauth_token_secret**. 
The **created_at** field is recommended because it must reflect the time of the guest account creation. If not present, the time of import will be used.

From Squawker simply go to Settings / Data then click on Import and select the JSON file with the guest accounts information.
That's it!.
