**If you prefer you can route every chat message to a local or private OpenAI-compatible server instead of the default cloud models. Once configured, all prompts (including with, @file, blog, etc.) go to your endpoint and return full file-edits just like the cloud service.**


### Get Started
**1.** Start Aye Chat
```
aye chat
```

**2.** Start the connection wizard:
```
llm
```
This command stores its settings in your user configuration file (`~/.ayecfg`). These settings can also be overridden by environment variables.

**3.** You will be prompted to enter the following:
* LLM API URL – e.g. http://localhost:11434/v1 (Ollama) or http://localhost:1234/v1 (LM-Studio)
* LLM API KEY – usually ollama or empty for local servers; your real Databricks token for DB endpoints
* LLM MODEL – the model name the server expects (e.g. llama3.2, gpt-3.5-turbo, databricks-meta-llama-3-1-70b-instruct)    

**4.** Check the status:
```
llm
```
Push enter to keep current values. The API Key input is hidden for security.

**5.** Start chatting normally. Every prompt now goes to your local endpoint.                                

### Clearing the config

```
llm clear
```
This command removes the three keys so you can switch back to cloud models or re-configure. 

### Requirements & Tips

* Server must expose **OpenAI-compatible chat completions** (/v1/chat/completions) and return JSON that contains an *answer_summary* and a *source_files* list.  
* Cancel configuration with ctrl + c.
* If the response is truncated, Aye shows a helpful message suggesting smaller prompts or the with command. 
* Context size is capped exactly like cloud models; large projects still use RAG to pick relevant files.
* History, snapshots, restore, diff, etc. work identically to cloud mode.

Once the endpoint is configured you can use the normal chat prompt; Aye Chat will automatically call your local server, stream the answer, and apply file edits exactly like the cloud version.