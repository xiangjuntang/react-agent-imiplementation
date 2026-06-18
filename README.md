# ReAct Agent Implementation

### Overview
This repo contains a simple implementation of the ReAct Agent Pattern for LLMs.
The base of this code is taken directly from Simon Wilison's approach outlined [here](https://til.simonwillison.net/llms/python-react-pattern)


### Running the code
To run the code you just need to plug in your openai api key.
The agent will then run in a loop in the command line awaiting questions until you type 'exit'

You can run this locally or by forking [this Repl](https://replit.com/@mattambrogi/Agent-Implementation)

### Other example queries
- "calculate: 4 * 7 / 3"
- "Has Simon been to Madagascar?"
- "Who was the first man on the moon?"

### Comparing agent with a raw LLM call
If you want to compare with straight up open ai call:
- Comment out `agent.query(user_query)`
- Add the following
```
from chat import Chat
chat = Chat()
chat_response = chat(user_query)
print("Chat Response:", chat_response)
```



