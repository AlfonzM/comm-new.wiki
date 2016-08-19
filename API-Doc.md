# Communication App API Docs

## Table of Contents

- [GET /php/conversations](#get-all-conversations)
- [GET /php/conversations/:id](#get-a-conversation-by-id)
- [POST /php/conversations/](#create-a-conversation)
- [PUT /php/conversations/:id](#edit-a-conversation)

## Conversations

### Get all Conversations

-- | &nbsp;
--- | ---
__URL__ | /php/conversations
__Method__ | GET
__Description__ | Get the list of all Conversations. A Conversation object contains the details of the Conversation (e.g. sharp, trigger, etc), and an array of PepperTalks under that Conversation.

#### URL Params

##### Trigger filter (optional)

- Returns complete conversations (with peppertalks/groups/user replies) filtered by trigger ID

	__Example:__

	```
php/conversations?trigger=3
	```
	
##### Complete filter (optional)

- If set to 0, returns conversation list only without childdren peppertalk/groups/userreplies. Default is 1.

	__Example:__
	
	```
php/conversations?complete=0
	```
	
	Returns:
	
	```javascript
[
    {
        "conversation_id": "1",
        "conversation_title": "Colors Conversation",
        "conversation_trigger": "1",
        "conversation_priority": "1",
        "conversation_dialogFile": "topic: ~Colors_Conversation() language: jpj  u:(a) \\vct=135\\ \\rspd=110\\ Hi what's your favorite color??? u1:(_[\"I like red\" \"Reddd!\"]) \\vct=135\\ \\rspd=110\\ Red is my favorite color too! u2:(_[\"Yey me too!\"]) \\vct=135\\ \\rspd=110\\ So nice! u3:(_[\"Bye pepper\" \"Ok goodbye\"]) \\vct=135\\ \\rspd=110\\ Bye human u1:(_[\"Green\"]) \\vct=135\\ \\rspd=110\\ I don't like green ",
        "conversation_language": "jpj",
        "conversation_client": "4"
    },
    {
        "conversation_id": "2",
        "conversation_title": "Questions",
        "conversation_trigger": "1",
        "conversation_priority": "1",
        "conversation_dialogFile": "topic: ~Questions() language:   u:(a) \\vct=135\\ \\rspd=110\\ Do you have a question for me? u1:([\"Where do you live?\"]) \\vct=135\\ \\rspd=110\\ I'm from Japan ",
        "conversation_language": "enu",
        "conversation_client": "4"
    }
]
	```

	

#### Sample Call

```javascript
$.ajax({
	url: "http://localhost:8888/php/conversations"
	dataType: "json",
	type: "GET",
	success: function(data){
		console.log(data);
	}
});
```

#### Sample response

```javascript
[
    {
        "conversation_id": "2",
        "conversation_title": "Second Conversation",
        "conversation_trigger": "1",
        "conversation_priority": "1",
        "conversation_sharp": "135",
        "conversation_speed": "110",
        "conversation_language": "jpj",
        "conversation_dialogFile": null,
        "conversation_client": 4,
        "conversation_dis": null,
        "pepperTalks": [
            {
                "pepperTalk_id": "4",
                "pepperTalk_group": "0",
                "pepperTalk_conversation": "2",
                "pepperTalk_text": "Hi what's your favorite color?",
                "pepperTalk_output": null,
                "pepperTalk_dis": "1",
                "groups": [
                    {
                        "group_id": "3",
                        "group_pepperTalkParent": "4",
                        "group_dis": "1",
                        "userReplies": [
                            {
                                "userReply_id": "4",
                                "userReply_group": "3",
                                "userReply_answer": "Red",
                                "userReply_dis": "1"
                            },
                            {
                                "userReply_id": "5",
                                "userReply_group": "3",
                                "userReply_answer": "I like red",
                                "userReply_dis": "1"
                            }
                        ],
                        "pepperTalk": {
                            "pepperTalk_id": "13",
                            "pepperTalk_group": "3",
                            "pepperTalk_conversation": "2",
                            "pepperTalk_text": "Red is my fave color too!",
                            "pepperTalk_output": null,
                            "pepperTalk_dis": "1"
                        }
                    }
                ]
            },
            {
                "pepperTalk_id": "13",
                "pepperTalk_group": "3",
                "pepperTalk_conversation": "2",
                "pepperTalk_text": "Red is my fave color too!",
                "pepperTalk_output": null,
                "pepperTalk_dis": "1",
                "groups": []
            }
        ]
    },
    {
        "conversation_id": "3",
        "conversation_title": "Third Conversation",
        "conversation_trigger": "3",
        "conversation_priority": "1",
        "conversation_sharp": "135",
        "conversation_speed": "110",
        "conversation_dialogFile": null,
        "conversation_client": 4,
        "conversation_dis": null,
        "pepperTalks": null
    }
]
```

[Back to top](#table-of-contents)

---

### Get a Conversation by ID

-- | &nbsp;
--- | ---
__URL__ | /php/conversations/:id
__Method__ | GET
__Description__ | Get a single Conversation object by ID. A Conversation object contains the details of the Conversation (e.g. sharp, trigger, etc), and an array of PepperTalks under that Conversation.

#### Sample Call:

Get Conversation object with conversation_id=1

```javascript
$.ajax({
	url: "http://localhost:8888/php/conversations/1"
	dataType: "json",
	type: "GET",
	success: function(data){
		console.log(data);
	}
});
```

#### Sample Response:

```javascript
{
    "conversation_id": "1",
    "conversation_title": "First Conversation",
    "conversation_trigger": "2",
    "conversation_priority": "0",
    "conversation_sharp": "0",
    "conversation_speed": "0",
    "conversation_language": "jpj",
    "conversation_dialogFile": null,
    "conversation_client": 4,
    "conversation_dis": null,
    "pepperTalks": [
        {
            "pepperTalk_id": "1",
            "pepperTalk_group": "0",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "Hi do you have a question?",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": [
                {
                    "group_id": "1",
                    "group_pepperTalkParent": "1",
                    "group_pepperParentConversation": "1",
                    "group_dis": "1",
                    "userReplies": [
                        {
                            "userReply_id": "1",
                            "userReply_group": "1",
                            "userReply_answer": "Do you like sports?",
                            "userReply_dis": "1"
                        },
                        {
                            "userReply_id": "2",
                            "userReply_group": "1",
                            "userReply_answer": "What sports do you like???",
                            "userReply_dis": "1"
                        }
                    ],
                    "pepperTalk": {
                        "pepperTalk_id": "2",
                        "pepperTalk_group": "1",
                        "pepperTalk_conversation": "1",
                        "pepperTalk_text": "I like football",
                        "pepperTalk_output": null,
                        "pepperTalk_dis": "1",
                        "groups": []
                    }
                },
                {
                    "group_id": "2",
                    "group_pepperTalkParent": "1",
                    "group_pepperParentConversation": "1",
                    "group_dis": "1",
                    "userReplies": [
                        {
                            "userReply_id": "3",
                            "userReply_group": "2",
                            "userReply_answer": "Where are you from?",
                            "userReply_dis": "1"
                        }
                    ],
                    "pepperTalk": {
                        "pepperTalk_id": "3",
                        "pepperTalk_group": "2",
                        "pepperTalk_conversation": "1",
                        "pepperTalk_text": "I'm from the UK",
                        "pepperTalk_output": null,
                        "pepperTalk_dis": "1",
                        "groups": []
                    }
                },
                {
                    "group_id": "4",
                    "group_pepperTalkParent": "1",
                    "group_pepperParentConversation": "1",
                    "group_dis": "1",
                    "userReplies": [
                        {
                            "userReply_id": "6",
                            "userReply_group": "4",
                            "userReply_answer": "Where do you live?",
                            "userReply_dis": "1"
                        },
                        {
                            "userReply_id": "7",
                            "userReply_group": "4",
                            "userReply_answer": "where do u live?",
                            "userReply_dis": "1"
                        }
                    ],
                    "pepperTalk": {
                        "pepperTalk_id": "5",
                        "pepperTalk_group": "4",
                        "pepperTalk_conversation": "1",
                        "pepperTalk_text": "I live in the UK",
                        "pepperTalk_output": null,
                        "pepperTalk_dis": "1",
                        "groups": []
                    }
                }
            ]
        },
        {
            "pepperTalk_id": "2",
            "pepperTalk_group": "1",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "I like football",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": []
        },
        {
            "pepperTalk_id": "3",
            "pepperTalk_group": "2",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "I'm from the UK",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": []
        },
        {
            "pepperTalk_id": "5",
            "pepperTalk_group": "4",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "I currently live in the UK",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": []
        }
    ]
}
```

[Back to top](#table-of-contents)

---

### Create a Conversation

-- | &nbsp;
--- | ---
__URL__ | /php/conversations
__Method__ | POST
__Description__ | Create a new conversation including all its child peppertalks, groups and user replies.

#### Required Params

- A Conversation must have an array of `pepperTalk` (Can be empty. First pepperTalk_group should be = 0)
- PepperTalks must have a `groups` array (can be empty)
- `groups` must have a `userReplies` array and the parent `pepperTalk` object

#### Sample Body Params

##### Headers:

```
Content-Type: application/json
```

##### Content:
```javascript
{
    "conversation_id": null,
    "conversation_title": "Second Conversation",
    "conversation_trigger": "1",
    "conversation_priority": "1",
    "conversation_sharp": "135",
    "conversation_speed": "110",
	"conversation_language": "jpj",
    "conversation_dialogFile": null,
    "conversation_client": 4,
    "conversation_dis": null,
    "pepperTalks": [
        {
            "pepperTalk_id": null,
            "pepperTalk_group": "0",
            "pepperTalk_conversation": null,
            "pepperTalk_text": "Hi what's your favorite color?",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": [
                {
                    "group_id": null,
                    "group_pepperTalkParent": null,
                    "group_dis": "1",
                    "userReplies": [
                        {
                            "userReply_id": null,
                            "userReply_group": null,
                            "userReply_answer": "Red",
                            "userReply_dis": "1"
                        },
                        {
                            "userReply_id": null,
                            "userReply_group": null,
                            "userReply_answer": "I like red",
                            "userReply_dis": "1"
                        }
                    ],
                    "pepperTalk": {
                        "pepperTalk_id": null,
                        "pepperTalk_group": "3",
                        "pepperTalk_conversation": null,
                        "pepperTalk_text": "Red is my fave color too!",
                        "pepperTalk_output": null,
                        "pepperTalk_dis": "1"
                    }
                }
            ]
        },
        {
            "pepperTalk_id": null,
            "pepperTalk_group": null,
            "pepperTalk_conversation": null,
            "pepperTalk_text": "Red is my fave color too!",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": []
        }
    ]
}
```

#### Sample Call

```javascript
var conversationData = {
    "conversation_id": null,
    "conversation_title": "A New Conversation",
    "conversation_trigger": "1",
    "conversation_priority": "1",
    "conversation_sharp": "135",
    "conversation_speed": "110",
    "conversation_language": "jpj",
    "conversation_dialogFile": "",
    "conversation_client": "4",
    "conversation_dis": "1",
    "pepperTalks": []
};

$.ajax({
	url: "http://localhost:8888/php/conversations"
	dataType: "json",
	data: conversationData,
	type: "POST",
	success: function(data){
		console.log(data);
	}
});
```

[Back to top](#table-of-contents)

---

### Edit a Conversation

-- | &nbsp;
--- | ---
__URL__ | /php/conversations/:id
__Method__ | PUT
__Description__ | Edit a conversation by ID and all its children peppertalks, groups and user replies. Newly created children with null ID's will be inserted to the database.

#### Sample Body Params

##### Headers:
```
Content-Type: application/json
```

##### Content:

```javascript
{
    "conversation_id": "1",
    "conversation_title": "This is a new Conversation Title",
    "conversation_trigger": "2",
    "conversation_priority": "0",
    "conversation_sharp": "0",
    "conversation_speed": "0",
	"conversation_language": "jpj",
    "conversation_dialogFile": null,
    "conversation_client": 4,
    "conversation_dis": null,
    "pepperTalks": [
        {
            "pepperTalk_id": "1",
            "pepperTalk_group": "0",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "Hi do you have a new question?",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": [
                {
                    "group_id": "1",
                    "group_pepperTalkParent": "1",
                    "group_dis": "1",
                    "userReplies": [
                        {
                            "userReply_id": "1",
                            "userReply_group": "1",
                            "userReply_answer": "Do you like sports?",
                            "userReply_dis": "1"
                        },
                        {
                            "userReply_id": "2",
                            "userReply_group": "1",
                            "userReply_answer": "What sports do you like???",
                            "userReply_dis": "1"
                        }
                    ],
                    "pepperTalk": {
                        "pepperTalk_id": "2",
                        "pepperTalk_group": "1",
                        "pepperTalk_conversation": "1",
                        "pepperTalk_text": "I like football",
                        "pepperTalk_output": null,
                        "pepperTalk_dis": "1"
                    }
                },
                {
                    "group_id": "2",
                    "group_pepperTalkParent": "1",
                    "group_dis": "1",
                    "userReplies": [
                        {
                            "userReply_id": "3",
                            "userReply_group": "2",
                            "userReply_answer": "Where are you from?",
                            "userReply_dis": "1"
                        }
                    ],
                    "pepperTalk": {
                        "pepperTalk_id": "3",
                        "pepperTalk_group": "2",
                        "pepperTalk_conversation": "1",
                        "pepperTalk_text": "I'm from the UK",
                        "pepperTalk_output": null,
                        "pepperTalk_dis": "1"
                    }
                },
                {
                    "group_id": "4",
                    "group_pepperTalkParent": "1",
                    "group_dis": "1",
                    "userReplies": [
                        {
                            "userReply_id": "6",
                            "userReply_group": "4",
                            "userReply_answer": "Where do you live?",
                            "userReply_dis": "1"
                        },
                        {
                            "userReply_id": "7",
                            "userReply_group": "4",
                            "userReply_answer": "where do u live?",
                            "userReply_dis": "1"
                        }
                    ],
                    "pepperTalk": {
                        "pepperTalk_id": "5",
                        "pepperTalk_group": "4",
                        "pepperTalk_conversation": "1",
                        "pepperTalk_text": "I live in the UK",
                        "pepperTalk_output": null,
                        "pepperTalk_dis": "1"
                    }
                }
            ]
        },
        {
            "pepperTalk_id": "2",
            "pepperTalk_group": "1",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "I like football",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": []
        },
        {
            "pepperTalk_id": "3",
            "pepperTalk_group": "2",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "I'm from the UK",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": []
        },
        {
            "pepperTalk_id": "5",
            "pepperTalk_group": "4",
            "pepperTalk_conversation": "1",
            "pepperTalk_text": "I currently live in the UK",
            "pepperTalk_output": null,
            "pepperTalk_dis": "1",
            "groups": []
        }
    ]
}
```

#### Sample Call

```javascript
var conversationData = {
    "conversation_id": 1,
    "conversation_title": "This is a new Conversation Title",
    "conversation_trigger": "1",
    "conversation_priority": "1",
    "conversation_sharp": "135",
    "conversation_speed": "110",
	"conversation_language": "jpj",
    "conversation_dialogFile": "",
    "conversation_client": "4",
    "conversation_dis": "1",
    "pepperTalk": null
};

$.ajax({
	url: "http://localhost:8888/php/conversations/1"
	dataType: "json",
	data: conversationData,
	type: "PUT",
	success: function(data){
		console.log(data);
	}
});
```

[Back to top](#table-of-contents)

---