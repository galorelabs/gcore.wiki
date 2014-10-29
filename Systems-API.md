Internal methods and functionalities to keep GCore running smoothly. Includes synchronization, backup, health checks, and other functionalities used internally by the system.

* `/systems/emails`
 * [POST /systems/emails](#post-systemsemails)
* `/systems/locks`
 * [POST /systems/locks](#)
 * [DELETE /systems/locks](#)

### POST /systems/emails
Send an email with "gcoreapi@gmail.com" as sender.

***Body Parameters***
* ***to*** - Email address of recepient. Example: recepient@email.com
* ***subject*** - Email subject. Example: Re: Friday Stand-up Meeting
* ***body*** - Email body

***Request***
```
Authorization: AUTHORIZATION_STRING
Content-Type: application/json
Accept: application/json
{
    "to": "recipient@email.com",
    "subject": "What time is it, where you are?",
    "body": "I miss you more than anything."
}
```

***Response***
```
200 (OK)
Content-Type: application/json
X-GCore-Version: 0.99
{"message":"Email  successfully sent."}
```
