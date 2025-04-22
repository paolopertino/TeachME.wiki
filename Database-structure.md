On this page, the DB structure is reported.

The technology proposed relies on a document-based database, namely MongoDB. Five different collections are used. It follows a brief description of each of those, together with some information regarding the documents they contain.

## chat_message_history 
The collection is managed internally (and entirely) by Langchain for storing conversation messages. It acts as a storage for implementing the memory of the chatbot.

```json
{
  "_id": {
    "$oid": "111aa111aaa11a1111aa1111"
  },
  "SessionId": "222ab222cde22f2222gh2222",
  "History": {
       "type": "human", 
       "data": {
           "content": "Hello :D.", 
           "additional_kwargs": {},
           "response_metadata": {}, 
           "type": "human", 
           "name": null, 
           "id": null, 
           "example": false
       }
   }
}
```
Here is a brief description of the parameters:
* _id (ObjectId): unique identifier of the message
* SessionId (string): identifier of the conversation containing this message (see [conversations section](#conversations))
* History (dict[...]): message stored with metadata. For a more in-depth view of the metadata look [here][message-history-params-link].

## conversations
This collection is used to save the conversation instances that have been created. It simply contains the main parameters identifying a conversation.

```json
{
  "_id": {
    "$oid": "222ab222cde22f2222gh2222"
  },
  "user_level": "beginner",
  "difficulty": "easy",
  "topic": "Last summer holidays",
  "teacher_email": "paolopertino@teachme.com",
  "student_email": "pietro@teachme.com",
  "time_limit": 5,
  "is_ended": false
}
``` 
Here is a brief description of the parameters:
* _id (ObjectId): unique identifier of the conversation.
* user_level (string): level of the user assigned to the conversation. Possible values are {beginner, intermediate, advanced}.
* difficulty (string): difficulty of the conversation to handle. Possible values are {easy, medium, challenging}.
* topic (string): the topic discussed in the conversation. Optional, defaults to None. If none, the conversation could span over any possible topic.
* teacher_email (string): email of the teacher who created the conversation.
* student_email (string): email of the student assigned to the conversation.
* time_limit (int): maximum duration (in minutes) of the conversation. Once the time is expired, the conversation is ended. Defaults to 5.
* parent_conversation_id (string): if the conversation has been created using the "Roles reversed challenge" feature, this field holds the unique identifier of the conversation from which the Reversed role challenge" has been triggered. Defaults to None.

## logs
Simple helper collection in which logs are stored.

```json
{
  "_id": {
    "$oid": "66263f5647e3291154f06458"
  },
  "log_type": "INFO",
  "message": "This is an INFO log",
  "time_stamp": {
    "$date": "2024-04-22T12:43:34.425Z"
  }
}
```
Here is a brief description of the parameters:
* _id (ObjectId): unique identifier of the log.
* log_type (string): type of the log. Possible values are {INFO, ERROR, CHATBOT}.
* message (string): content of the log.
* time_stamp (timestamp): timestamp of the log.

## managed_conversations
This collection holds a restructured version of the `chat_message_history` collection. It is used to collect the whole conversation's messages within a single document to provide additional features regarding spelling mistake correction, synonyms challenge, pronunciation challenge, the prompt for the reversed roles challenge, and overall feedback.

```json
{
  "_id": {
    "$oid": "222ab222cde22f2222gh2222"
  },
  "messages": [
    {
      "message_content": "Hi chatbot",
      "role": "human",
      "feedback": {
        "hasMistake": true,
        "messageFeedback": "Typically, when addressing a chatbot, you would say 'Hello chatbot' or 'Hi chatbot.' It is more common to use 'Hello' at the beginning of a conversation."
      },
      "synonyms": [],
      "pronunciation": []
    },
    {
      "message_content": "Hello! How are you today? What hobbies do you enjoy in your free time?",
      "role": "ai",
      "feedback": null,
      "synonyms": null,
      "pronunciation": null
    },
    {
      "message_content": "I am fine thank you. I just delivered a university project and together with my team we got a very good grade. My favorite hobby I think that is is playing tennis!",
      "role": "human",
      "feedback": {
        "hasMistake": true,
        "messageFeedback": "The correct way to say the last sentence would be: 'I think my favorite hobby is playing tennis.'"
      },
      "synonyms": [
        "delivered",
        "submitted",
        "handed in",
        "completed"
      ],
      "pronunciation": []
    },
    {
      "message_content": "That's fantastic to hear about your successful university project! Congratulations on the good grade! Tennis is a great hobby. How long have you been playing tennis, and what do you enjoy most about it?",
      "role": "ai",
      "feedback": null,
      "synonyms": null,
      "pronunciation": null
    },
    {
      "message_content": "uhm, I have been playing tennis since I was a child I don't remember the exact date. In any case I love individual sports and especially tennis since it always give chances of fixing previous errors to still win the game.",
      "role": "human",
      "feedback": {
        "hasMistake": true,
        "messageFeedback": "The correct form is 'gives' instead of 'give'. The verb 'give' should agree with the singular subject 'tennis'. The corrected sentence should be 'especially tennis since it always gives chances of fixing previous errors to still win the game.'"
      },
      "synonyms": [
        "individual",
        "personal",
        "solitary",
        "private"
      ],
      "pronunciation": []
    },
    {
      "message_content": "That's impressive that you've been playing tennis for a long time! It's true that tennis offers opportunities for improvement and strategy during the game. Do you have a favorite tennis player that you admire or draw inspiration from?",
      "role": "ai",
      "feedback": null,
      "synonyms": null,
      "pronunciation": null
    },
    {
      "message_content": "Yes. My favorite player is Roger Federer. Together with Rafa Nadal and Djokovic he is probably one of the greatest of all time. Unfortunately he retired few years ago...",
      "role": "human",
      "feedback": {
        "hasMistake": true,
        "messageFeedback": "The correct verb tense should be 'retired a few years ago' instead of 'retired few years ago.' The word 'a' is needed before 'few years ago' to indicate that it happened in the past."
      },
      "synonyms": [
        "retired",
        "resigned",
        "stepped down",
        "quit"
      ],
      "pronunciation": [
        "Federer",
        "Nadal",
        "Djokovic",
        "retired"
      ]
    },
    {
      "message_content": "Roger Federer is indeed a tennis legend! His skills and sportsmanship have inspired many tennis enthusiasts. Even though he has retired, his legacy in the sport continues to inspire many players. Do you follow any current tennis players or tournaments now that Federer has retired?",
      "role": "ai",
      "feedback": null,
      "synonyms": null,
      "pronunciation": null
    },
    {
      "message_content": "Jannik Sinner",
      "role": "human",
      "feedback": {
        "hasMistake": false,
        "messageFeedback": ""
      },
      "synonyms": [
        "Sinner",
        "wrongdoer",
        "transgressor",
        "evildoer"
      ],
      "pronunciation": [
        "Sinner"
      ]
    },
    {
      "message_content": "Jannik Sinner is a promising young talent in the world of tennis! It's exciting to see new players making their mark in the sport. Have you had the chance to watch any of his matches or follow his progress in tournaments?",
      "role": "ai",
      "feedback": null,
      "synonyms": null,
      "pronunciation": null
    }
  ],
  "role_reversed_prompt": "",
  "overall_feedback": "Thank you for engaging in this conversation and sharing about your university project success and your passion for tennis. Your enthusiasm for both topics shines through, which is great for building rapport in a conversation.\n\n**Strengths:**\n1. **Expressing Achievements:** You effectively communicated your recent success with the university project and the good grade you received, showcasing a positive accomplishment.\n2. **Passion for Tennis:** Your love for tennis comes across clearly in your responses, especially when you mentioned enjoying the strategic aspect of the game and your admiration for players like Roger Federer.\n\n**Areas for Improvement:**\n1. **Clarity and Detail:** Try to provide more specific details when discussing your experiences. For instance, instead of saying you've been playing tennis since you were a child without remembering the exact date, you could estimate the years or talk about memorable moments in your tennis journey.\n2. **Elaboration and Engagement:** When discussing your favorite player, Roger Federer, you briefly mentioned his retirement without expanding on how his style or achievements influenced your love for tennis. Providing more depth to your responses can enrich the conversation.\n\n**Suggestions for Improvement:**\n1. **Share Personal Experiences:** Try to share personal anecdotes or specific instances related to playing tennis or watching matches. This can make your responses more engaging and relatable.\n2. **Ask Questions:** To keep the conversation dynamic, consider asking your conversational partner questions about their interests or opinions, which can lead to more interactive and enjoyable exchanges.\n3. **Expand on Ideas:** When discussing tennis players or tournaments, delve deeper into why you admire certain players or what excites you about current matches. This can add depth to the conversation and invite further discussion.\n\nOverall, your participation in the conversation was positive. By incorporating more details, personal insights, and interactive elements, you can further enhance your communication skills and enrich future conversations. Keep up the good work and continue sharing your experiences and interests with enthusiasm!"
}
```
Here is a brief description of the parameters:
* _id (ObjectId): unique identifier of the conversation. It matches the `_id` field of the related conversation document in the `conversations` collection (see [conversations](#conversations)).
* messages (list[dict]): list of the messages sent both by the user and chatbot in the conversation. The list is populated as the conversation is ongoing.
* role_reversed_prompt (string): prompt to use for instantiating a new conversation based on the current one with the "Roles reversed" challenge. This field is compiled upon request at the end of the conversation. Defaults to "".
* overall_feedback (string): overall feedback of the conversation held by the user, based only on the user responses to the chatbot. It is compiled when the conversation is terminated.

Each message contains the following fields:
* message_content (string): content of the message.
* role (string): specifies whether the message comes from the user or from the chatbot. Possible values are {human, ai}.

<ul>
    <li>feedback (dict): feedback of the message content. Populated only if the message is a human message. If the message is an ai message this field is `null`.
    <ul>
        <li>hasMistake (bool): true if the user message contains a mistake, false otherwise.</li>
        <li>messageFeedback (string): actual feedback of the user message.</li>
    </ul> 
    </li>
</ul>

* synonyms (list): array of synonyms of a particularly interesting word that figures in the sentence. The first element of the list is the interesting word extracted by the user message, while the following fields are potential synonyms of that word. If the message is an ai message this field is `null`. Defaults to [] if no particularly interesting words have been found in the user message.
* pronunciation (list): list of particularly difficult words to pronounce. If the message is an ai message, this field is `null`. Defaults to [], if no particularly difficult words have been found in the user message.

## user_data
This collection holds the relevant user data.
> **Note**: the application has been built for demonstration purposes only. The fields related to private user data and their general management within the application should be handled in a more secure way before deploying the application in production.

For more advanced tools for improving the security of the application please refer to the [Bitwarden Library][bitwarden-library-link].

```json
{
  "_id": "1a1aa11a-111a-1a11-1111-aaa11a1111a1",
  "username": "paolopertino",
  "password": "TeachMeTest2000!",
  "email": "paolopertino@teachme.com",
  "role": "student",
  "friends": [
    "pietro@teachme.com"
  ]
}
```
Here is a brief description of the parameters:
* _id (ObjectId): unique identifier of the user.
* username (string): username of the user.
* password (string): password of the user.
* email (string): registration email of the user.
* role (string): role of the user. Possible values are {student, teacher}.
* friends (list): it contains the emails of the students of a teacher if the user is a teacher, or it contains the email of the teacher if the user is a student. Defaults to []. 

<!-- LINKS -->
[message-history-params-link]: https://python.langchain.com/v0.1/docs/modules/memory/
[bitwarden-library-link]: https://github.com/bitwarden/passwordless-python