Anonymous message REST API

'''Create or change message'''

{| class="wikitable"
|Method
|POST
|-
|URL Params
|
'''Required:'''<br>
'''id''': string, message identifier<br>
'''message''':  string, message<br>
|-
|Success Response
|
<source lang="javascript">
{
    "status": 200,
    "message": "Message created or modified"
}
</source>
|-
|Error Response
|
For empty '''id''' or '''message''':
<source lang="javascript">
{
    "status": 400,
    "message": "Enter id or/and message"
}
</source>
For other cases:
<source lang="javascript">
{
    "status": 400,
    "message": "Something gone wrong"
}
</source>
|-
|}

'''Read message'''

{| class="wikitable"
|Method
|POST
|-
|URL Params
|
'''Required:'''<br>
'''id''': string, message identifier<br>
|-
|Success Response
|
<source lang="javascript">
{
    "status": 200,
    "message": "<content>"
}
</source>
|-
|Error Response
|
For empty '''id''':
<source lang="javascript">
{
    "status": 400,
    "message": "Enter id"
}
</source>
If message not exist:
<source lang="javascript">
{
    "status": 400,
    "message": "Message not exist"
}
</source>
For other cases:
<source lang="javascript">
{
    "status": 400,
    "message": "Something gone wrong"
}
</source>
|-
|}