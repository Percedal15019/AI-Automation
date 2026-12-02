<h1>🤖 AI Automation</h1>

**AI automation** is the use of artificial intelligence to automate tasks and processes that would typically require human intelligence. It combines AI technologies like machine learning and natural language processing with automation to perform intelligent actions, analyze data, and make decisions, going beyond traditional rule-based automation. This approach improves efficiency, accuracy, and productivity, allowing human workers to focus on more strategic work.

In this repository, i will talk about what and why i learn about AI automation and how can you easily implement it in your daily life as well.

<br>

<h2>👨‍💻 Introduction</h2> 

Sending custom messages to anyone, emails, posts and so on tasks can be automate with the help of some tools. In this repo, I will talk about **n8n** which is an automation platform were you can create your own easy and simple automation without coding.

As by using this, you dont have to waste much of your time in deployment as it can be reused easily and modified as per users need. So i highly recommend it to you. In here, your **Visualization** matters 😎

<br>

# <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/n8n.svg" width="80"> 

**n8n** is an open-source, low-code workflow automation tool that helps users connect applications and services to automate repetitive tasks. It uses a visual, node-based interface for building workflows, but also allows for custom code, making it flexible for both non-technical and technical users.

Its full form is **"Nodemation"** and there are 8 letters seperating n from n so n8n i dont care thats how it was named thats all.

<br>

<h2>🔃 Installation</h2> 

  > [!TIP]
> You can use n8n from the their official website https://n8n.io/ but i wanted to try a different approach so please take a note of it:

- Downlaod <a href="https://www.docker.com/products/docker-desktop/">**Docker Desktop**</a> from there official website. Download as per your device requirements from it.
- After installing docker, go to the Image tab and search for n8n, go for the n8n/latest one and download it.
- Also after downloading, enter your folder directory were you want to store all your n8n workflows carefully.
- Go to the Container tab and there you can see your n8n is ready is deploy easily.
- Run the command and create your personal account in it and you are good to go.
- Then you can successfully run your workflows effortlessly.

Here, the youtube link is provided if you have any additional queries ---> https://youtu.be/1QR-fz-JCA4

Now i am going to show some of my workflows to you which i am working on.

<br>

# 🏃‍♂️‍➡️ Workflows 

<br>

| **INDEX** |
| ------------- |
| ৹ [AI ChatBot](#-ai-chatbot) |
| ৹ [MCP Server](#-mcp-server) |
| ৹ [Web Search](#-web-search) |
| ৹ [SupaBase & Postgres](#-supabase--postgres) |
| ৹ [RAG Agent](#-rag-agent) | 
| ৹ [Audio Transcription & ChatBot](#-audio-transcription--chatbot) |
| ৹ [Hierarchical Multi-Agent System](#-hierarchical-multi-agent-system) |
| ৹ [Adaptive Web Scraper](#-adaptive-web-scraper) | 

<br>

---

<h2>→ AI ChatBot</h2>

An **AI chatbot** is a software program that uses artificial intelligence, specifically natural language processing (NLP) and machine learning (ML), to simulate human conversation and respond to user inquiries in real time.

This is one of my first workflows that I created the reason of this is that i can easily deploy my AI agents very easily in any of my projects or websites. Its super easy to understand and you just to insert your API key inside the credientials (if you have more API keys its recommended that you create new credentials)

The below is the visual representation: 

<table><tr><td><img src="images/AI%20Chatbot.png" width="500"></td></tr></table>

<br>

You can chat with it seamlessly and you would just need to put the URL from the "When chat message is received" just double click it and you can easily deploy it in any HTML or python code.

It creates a small chat icon in the right bottom corner of your front page.

> Download Link ⇉ [AI ChatBot](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/Chatbot.json)   

<br>

---

<h2>→ MCP Server</h2>

An **MCP server** is a program that acts as a backend for the Model Context Protocol (MCP), enabling AI agents to access external tools and data. It provides the AI with up-to-date information, such as business software, APIs, and knowledge bases, which helps make its responses more accurate and reduces "hallucinations".

How MCP Server Works: 
1. **User Request**: A user asks the AI something requiring external info (e.g., "What's todays weather ?").
2. **Client Encodes Request**: The MCP client in the Host structures this into an MCP request.
3. **Server Identification**: The client/host determines which server (e.g., a financial API, weather API) has the capability.
4. **Tool Discovery**: The client asks the server what it can do, receiving a list of tools (e.g., run_query(sql_string)).
5. **Data Fetch**: The client sends a request to the server to use a tool (e.g., run a SQL query).
6. **Context & Response**: The server performs the action, gets data (e.g., revenue numbers, weather report), and sends it back as structured context to the client.
7. **LLM Generates Answer**: The Host's LLM uses this real-time data (not just its training) to generate an accurate response for the user. 

<br>

<table><tr><td><img src="images/MCP%20Server.png" width="700"></td></tr></table>

<br>

In the above workflow, i have actually used a [Firecrawl](https://www.firecrawl.dev/) as my MCP server, the other alternatives are [Brave Search API](https://brave.com/search/api/) which works the same. Every MCP server has there respected API key, so put it as per. 

> Download Link ⇉ [MCP Server](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/MCP-Server.json)   

<br>

---

<h2>→ Web Search</h2>

A **Web Search Engine** is a software system that helps users find information on the World Wide Web by indexing content and returning a list of relevant results for a user's query. It works by using automated programs called crawlers or spiders to discover and index web pages, then using algorithms to rank the pages based on relevance, quality, and other factors to present the most useful results to the user. Examples of popular search engines include Google, Bing, and Yahoo.

Web search using Large Language Models (LLMs) is an advanced approach where AI systems leverage their natural language understanding capabilities to interpret user intent, retrieve information from the web (often in real-time), and synthesize a direct, conversational answer, rather than simply providing a list of links. 

How Web Search Works: 

- A “When chat message received” trigger starts the workflow whenever a user sends a message into your chat interface.​

- The message is passed to an AI Agent node, which is configured with an [OpenRouter Chat Model](https://openrouter.ai) as its main LLM, a Simple Memory store for conversation context, and a [Perplexity Web Search tool](https://www.perplexity.ai) for real‑time information from the internet.​

- The AI Agent can respond purely from the model, use stored memory, or call the Perplexity tool when it needs fresh web results before replying as per its requirements.

<br>

<table>
  <tr>
    <td align="center"><b>Web‑Aware AI ChatBot</b></td>
    <tr>
    <td><img src="images/Web%20Search%20Using%20Perplexity.png" width="700"></td>
  </tr>
</table>

<br>

It is basic and simple without any requirements of http request node which makes things complicated (for me you are free to try as all) easy to deploy.

> Download Link ⇉ [Web Search](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/Web%20Search%20Using%20Perplexity.json)

<br>

---

<h2>→ SupaBase & Postgres</h2>

[**Supabase**](https://supabase.com/) is an open-source backend-as-a-service (BaaS) platform built around a core [PostgreSQL database](https://www.postgresql.org/). Supabase is a platform that provides a managed PostgreSQL database along with additional features needed to build a modern application backend quickly, functioning as an alternative to services like Google's Firebase. On top of that database, Supabase bundles additional backend capabilities like authentication, instant APIs, realtime subscriptions, edge/serverless functions, and file storage.

[**PostgreSQL (Postgres)**](https://www.postgresql.org/) is a powerful, open-source, object-relational database management system (RDBMS) renowned for its reliability, feature robustness, and performance. It is a mature, battle-tested database engine that provides a structured, relational data model, full SQL query capabilities, and strong ACID (Atomicity, Consistency, Isolation, Durability) compliance. It supports rich data types (including JSON), complex queries, and an extensive ecosystem of extensions (like PostGIS for geospatial data or pgvector for AI applications). 

PostgreSQL is the database engine itself, while Supabase is a full development platform built on top of that engine.

<br>

<table>
    <tr>
    <td><img src="images/Uploading%20Documents%20to%20SupaBase%20Vector%20Store.png" width="750"></td>
    <td><img src="images/ChatBot%20with%20Postgres%20Chat%20Memory.png" width="850"></td>
  </tr>
</table>

<br>

The plus point of this is that all the data is stored in a cloud and can be accessed it without using the "Simple Memory" node which uses your systems performance as well as memory.

> Download Link ⇉ [SupaBase & Postgres](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/Supabase%20%26%20Postgres.json)

<br>

---

<h2>→ RAG Agent</h2>

**RAG, or Retrieval-Augmented Generation**, is an AI technique that enhances large language models (LLMs) by first retrieving relevant information from external sources and then using that information to generate a more accurate and up-to-date response. It combines the strengths of a retrieval system (to find data) and a generative model (to create text).

How RAG works:

- **Retrieval**: When a user asks a question, a retriever component searches an external knowledge base (like documents, databases, or the internet) for relevant information.
- **Augmentation**: The retrieved information is then combined with the original user prompt, creating an "augmented" prompt.
- **Generation**: This augmented prompt is passed to an LLM, which uses both the original context and the newly retrieved data to generate a comprehensive and factually grounded response.

The following are the images of the Fully Understanding and Reliable RAG Agent which will help you anytime:

<br>  

<table>
  <tr>
    <td align="center"><b>Automated RAG Pipeline: Google Drive to Pinecone</b></td>
    <td align="center"><b>Context-Aware Support Agent</b></td>
  <tr>
    <td><img src="images/File%20Uploading%20to%20Pinecone%20via%20Drive.png" width="800" /></td>
    <td><img src="images/Analyzing%20the%20File%20For%20Chatting.png" width="800" /></td>
  </tr>
</table>   

<br>

From the First Part, we have understand that: 

1. **The Trigger (Start):**

  - Node: When clicking 'Execute workflow'
  - Function: This is a manual trigger. The process starts only when a user explicitly clicks the "Test" or "Execute" button in the n8n interface.

2. **The Data Source:**

  - Node: Download files From Drive (Google Drive)
  - Function: It connects to Google Drive to download a specific file. This acts as the raw knowledge source for your AI.

3. **The Storage Destination:**

  - Node: <a href="https://www.pinecone.io/">**Pinecone Vector Store**</a> 
  - Function: This is the core "sink" where data ends up. Pinecone is a popular vector database used to store high-dimensional data (vectors) that represent the meaning of text.

<br>

From the Second Part, we have understand that:

1. **Trigger (When chat message received):**
   
  - The workflow initiates whenever a user sends a message.

2. **The Core Brain (AI Agent):**

  - This central node orchestrates the logic. Instead of just answering blindly, it uses connected "peripherals" (tools and memory) to formulate a smart response.

3. **Knowledge Base (Vector Store Tool):**

  - The agent is equipped with a tool to "look up" information.
  - It uses Pinecone, a popular vector database, to store and retrieve knowledge that the LLM wasn't trained on (e.g., your specific company data or documents).
  
4. **Memory (Window Buffer Memory):**
   
  - The agent isn't amnesiac; it remembers the context of the current conversation (a "window" of recent messages), allowing for back-and-forth dialogue rather than just one-off Q&A.

<br>

And finally it looks like this at the end: 

<br>

<table>
  <tr>
    <td align="center"><b>RAG-Enhanced AI Chatbot Workflow </b></td>
    <tr>
    <td><img src="images/Full%20Workflow%20Of%20RAG%20Agent.png" width="1000"></td>
  </tr>
</table>

<br>

> Download Link ⇉ [RAG Agent](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/Talk%20with%20your%20Drive%20folder%20RAG.json)   

<br>

> [!NOTE]
> 1. In the first stage, we can see that I have used Google drive as my uploading tool, it requires you to have a client id and client secret which can be found in <a href="https://cloud.google.com/">**Google cloud**</a>.
> 2. You have to login in with the account you are currently in with n8n. And then go to Clients tab and fill the required details and get your client id and secret. (Here is the link for step-by-step setup ——> https://www.youtube.com/watch?v=CdssoZAslq0 )
> 3. Also copy and paste the secret somewhere safe first.
> 4. Connect your pinecone account using its API Key and put the embedding model.
> 5. If you have <a href="https://openai.com">**OpenAI’s API Key**</a> then use embedding small model in pinecone and same in n8n as well. I chose ollama because I don’t like openAI at all and its free plan is the worst. But <a href="https://ollama.com">**Ollama**</a> is GOATed because of it runs locally so I will recommend it (but if you have OpenAI’s API Key then use it.)
> 6. Also I will recommend using <a href="https://openrouter.ai">**OpenRouter**</a> as with only one API Key you can access many different free AI models easily and no need to sign in for different AI models.

<br>

---

<h2>→ Audio Transcription & ChatBot</h2>

It transform audio files into searchable, interactive knowledge with automated transcription and speaker labeling from [AssemblyAI](https://www.assemblyai.com/). 

It is designed for scenarios where users upload audio files, which are transcribed and summarized automatically, then stored as embeddings in Pinecone for later retrieval. A chatbot uses this indexed data to provide context-aware answers based on previous audio content.

Also, this workflow enables an end-to-end audio transcription and conversational AI chatbot system, leveraging AssemblyAI for transcription and summarization, [Ollama](https://ollama.com) for embeddings and [OpenRouter](https://openrouter.ai) for chat, and [Pinecone](https://www.pinecone.io) as a vector database storage.

<br>

The following are the image of the Fully Understanding and Reliable Audio Transcriping Chat Agent which will help you anytime:

<table>
  <tr>
    <td>
      <img src="images/Audio%20Transcription%20%26%20ChatBot.png" width="1100">
    </td>
  </tr>
</table>

<br>

How it works:

1. **Uploading Audio to AssemblyAI**:

  - **On form Submission**: The process starts when a user uploads a file via this trigger. It likely accepts an audio file from a frontend form.

  - **HTTP Request (Upload)**: The workflow sends the uploaded audio file to AssemblyAI, a service specializing in Speech-to-Text (transcription).

  - **HTTP Request (Transcript)**: This initiates the transcription job and returns a "job_id" that is needed to track progress.

<br>

2. **The Polling Loop**:

*Transcribing audio takes time, so the workflow cannot proceed immediately. It uses a "polling" mechanism to check for completion.*

  - **Wait**: The workflow pauses for a set time (e.g., 5-10 seconds) to give the server time to process.

  - **HTTP Request (Get Status)**: It uses the job_id from Step 1 to ask AssemblyAI: "Is the transcription done yet?"

  - **If Node**: This checks the status.

      - **False (Not done)**: It loops back to the "Wait" node to try again later.

      - **True (Completed)**: It breaks the loop and moves to the next step, carrying the finished text transcript.

<br>

3. **Vectorization & Logging**:

  - **Convert to File**: Converts the raw text transcript into a file format n8n can process.

  - **Pinecone Vector Store**: This is the core database. It doesn't just store text; it stores "vectors" (mathematical representations of meaning).

      - **Ollama Embeddings**: It uses Ollama (a tool for running local AI models) to convert the text into these vectors.

      - **Recursive Character Text Splitter**: It chops the long transcript into smaller, manageable chunks so the AI doesn't get overwhelmed.

  - **Append row in sheet**: Finally, it logs the details (likely the filename, transcription status, or ID) into a spreadsheet (like Google Sheets) for record-keeping.

<br>

4. **The AI ChatBot**:

  - **When chat message received**: The trigger for the chat interface.

  - **AI Agent**: This is the "brain" that manages the conversation. It has access to three key components:

       - **OpenRouter Chat Model**: The Large Language Model (LLM) that generates the actual human-like answers.

       - **Simple Memory**: Allows the bot to remember previous messages in the current conversation. Also Postgres is recommended while using this workflow.

       - **Pinecone Vector Store (Tool)**: This allows the agent to "look up" information. When you ask a question, the agent searches the Pinecone database (created in Step 3) for the specific parts of the audio transcript that are relevant to your question, using the Ollama embeddings model to match meanings.

<br>

> Download Link ⇉ [Audio Transcription & ChatBot](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/Audio%20Transcription%20%26%20ChatBot.json)

<br>

Summary of Technologies Used

- [**AssemblyAI**](https://www.assemblyai.com/): For converting Audio to Text.

- [**Pinecone**](https://www.pinecone.io): A Vector Database for storing and searching the text context.

- [**Ollama**](https://ollama.com): Likely running a local model (like Llama3 or Mistral) to generate embeddings (numerical data for the text).

- [**OpenRouter**](https://openrouter.ai): Provides access to powerful LLMs (like GPT-4 or Claude) to power the chat response.

<br>

> [!NOTE]
> 1. Always upload **Audio files** in mp3 format.
> 2. Make sure that the audio file dont have much music in it as it would alter the output.
> 3. Also you can monitor what output it produces with the help of **Google Sheets**.
> 4. To enable the Google Sheet API, it would have to enable it from the [Google Cloud](https://cloud.google.com), search for google sheets and enable it from there.
> 5. Remember to save your Accounts Client Id and Clint Secret to a safe place.
> 6. Also, its recommended to use [Postgres Chat Memory](https://www.postgresql.org/) as it is more reliable for future proofing.

<br>

---

<h2>→ Hierarchical Multi-Agent System</h2>

An intelligent, modular automation system powered by n8n that uses a hierarchical multi-agent architecture. It features a central "Orchestrator" agent capable of intelligently delegating complex tasks—ranging from email management and document summarization to real-time news retrieval—to specialized sub-agents.

This workflow is designed to implement a Multi-Agent AI system within n8n that intelligently routes user queries to specialized sub-agents or tools. It targets use cases involving **document retrieval and summarization, email management via Gmail, and fetching recent news data**, all orchestrated through a coordinating AI agent.



<br>

<table>
  <tr>
    <td>
      <img src="images/Multi%20Agentic%20Workflow.png" width="1000">
    </td>
  </tr>
</table>

<br>

Here is the breakdown of how **Hierarchical Multi-Agent System** operates:

1. **Main AI Agent** (The Orchestrator):

*This is the central "brain" and the only interface the user interacts with directly.*

  - **Role**: It acts as a router or project manager. When a chat message comes in, it analyzes the intent.

  - **Decision Making**: Instead of doing everything itself, it decides which tool to use. If you ask about emails, it calls the Gmail Sub-Agent. If you ask about stored documents, it calls the RAG Sub-Agent. If you ask for current events, it uses the News Fetcher.

<br>

2. **Gmail Sub-Agent** (The Secretary):

  - **Capabilities**: It has specific tools to Get messages (read inbox), Create drafts, and Send messages.

  - **Autonomy**: The Main Agent passes the request (e.g., "Draft a reply to John"), and this sub-agent handles the specific API logic with Gmail to execute it.

<br>

3. **News Fetcher** (The Researcher):

  - **Function**: A direct tool (HTTP Request) connected to [News API](https://newsapi.org).

  - **Use Case**: This gives the Main Agent access to real-time external data, preventing hallucinations about current events.

<br>

4. **RAG Sub-Agent** (The Librarian):

*This agent handles "Knowledge Retrieval" (Retrieval-Augmented Generation).*

  - **Knowledge Base**: It connects to Pinecone Vector Database (using Embeddings Ollama to understand context). This allows it to answer questions based on specific, private data that isn't on the public internet.

  - **Nested Capability**: It has a tool called "Call sub agent 2", which calls **"The Analyst"**.

<br>

5. **Document Summary Sub-Agent** (The Analyst):

*This is a utility workflow that runs in the background when triggered.*

  - **Trigger** : "When Executed by Another Workflow", This is only triggered by the RAG Agent or the Main AI Agent if required.

  - **Pipeline**: It downloads a file from Google Drive, extracts the text, converts it to Markdown, and uses a Basic LLM Chain to summarize it.

  - **Purpose**: This creates a clean summary of complex documents so other agents can understand them easily without reading the whole file every time.

<br>

> Download Link ⇉ [Hierarchical Multi-Agent Systeml](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/Multi%20Agentic%20Model.json)

<br>

This architecture is designed for enterprise-grade personal assistance. Instead of a single, monolithic chatbot attempting to handle every request (and often failing at edge cases), this system mimics a corporate structure: a Manager (Main Agent) delegates work to a Specialist (Sub-Agent), ensuring higher accuracy, better modularity, and easier debugging.

<br>

> [!NOTE]
> 1. To enable the Gmail API, it would have to enable it from the [Google Cloud](https://cloud.google.com), search for Gamil and enable it from there.
> 2. Remember to save your Accounts Client Id and Clint Secret to a safe place.
> 3. Sometimes the [News Fetcher](https://newsapi.org) may give the latest news (I think thats for the paid plan but it still gives a valid and correct news)
> 4. Also, its recommended to use [Postgres Chat Memory](https://www.postgresql.org/) as it is more reliable for future proofing.

<br>

---

<h2>→ Adaptive Web Scraper</h2>

It is an AI-driven automation pattern designed to extract structured data from any website without any need of custom code, hardcoded CSS selectors or pre-built spreadsheet templates.

Traditionally, **scrapers are fragile**. The second a website tweaks its layout, they break and hallucinates. Also you have to spend time manually map out all the exact columns and rules for every single new site you want to target.


<br>

<table>
  <tr>
    <td>
      <img src="https://github.com/Percedal15019/AI-Automation/blob/main/images/Universal%20Adaptive%20Web%20Scraper.png" width="2000">
    </td>
  </tr>
</table>

<br>

How it works: 

1. **Uploading URL to Browserless** (Data Collection):

*It renders the **submitted URL** in a cloud browser and strips its **HTML into clean Markdown**.*

- **On form submission**: Acts as the trigger, it asks 2 questions to the user:

    - URL of the Website
    - What do u want to scrape ?

- **HTTP Request Node**: URL is send to [Browserless](https://www.browserless.io/) (a headless browser service) to fetch the webpage's raw HTML/content (and optionally take a screenshot, though the **Screenshot API** branch which is currently disconnected).

- **Data Stripping**: Raw webpages are full of invisible code that eats up thousands of **AI tokens** without adding useful data. This section strips out:  

    - '**svg**' = Long strings of random characters used to render inline graphics.
    
    - '**script**' and '**href**' = JavaScript logic and metadata.
  
    - '**style**' = CSS styling rules.
  
    - '**nav**' and '**footer**' = • Navigation menus and bottom-of-page links that usually distract the AI from the main content.

*Converts it into clean Markdown syntax*. 
Ultimately, it compresses a massive, messy webpage into lightweight, structured text that drastically reduces AI token costs and prevents your LLM agents from getting confused by raw code.

<br>

2. **Constructing the Architecture for Google Sheets** (Planning & Chunking):


- **Spreadsheet Architect**:
  
  - An AI Agent node that analyzes the cleaned webpage content to determine the **best table schema** (e.g., deciding what the column headers should be).

- **Data Splitter**:

  - It is an intelligent, goal-aware LLM chunking node designed to prevent **token limit errors** and improve **accuracy**. It works by taking full webpage Markdown into a clean **JSON** list of individual item blocks so they can be processed one by one.

<br>

3. **Loop the Chunks and Fill the Row and Column Data** (Extraction & Storage):

*It iterates through each isolated text chunk one by one, uses LLM to extract its details into your custom column headers and writes the **structured rows** directly into **Google Sheets**.*

- **Code Formatter**: Prepares and formats the split chunks and schema instructions so they are ready for iteration.

- **Loop Over Items**: It Splits it into **Batches** that processes each **chunk** of webpage data one by one.

- **Web-Parsing Engine**: It extracts structured data from each individual text chunk and maps it strictly to the **custom column headers** created earlier by the Spreadsheet Architect. 

- **Unpack Row Data**: A Code node that transforms the LLM's structured output into individual items/rows that n8n can map to spreadsheet columns.

- **Dynamic Google Sheet Writer**: Appends the parsed rows into a Google Sheet, then loops back to process the next chunk until **all data is extracted**.

<br>

> Download Link ⇉ [Adaptive Web Scraper](https://github.com/Percedal15019/AI-Automation/blob/main/workflow/Universal%20Adaptive%20Web%20Scraper.json)  

<br>

This architecture is designed to turn any messy, unstructured website into a clean, ready-to-use Google Sheet in seconds. Simply by entering a URL and describing what you want in plain English.

<br>

> [!NOTE]
> 1. **Why Browserless** - It is a cloud-based **headless browser endpoint** that opens a webpage in a real Chrome instance, executes all its JavaScript, and returns the final, fully rendered HTML.
> 2. Other alternatives are [Firecrawl](https://www.firecrawl.dev/scrape) and [Jina Reader](https://jina.ai/reader/) as they are simpler because they automatically convert the rendered page directly into **clean Markdown** (eliminating the data stripping node).
> 3. This workflows strips all **hyperlinks, URLs and images/png/photos** from the website, so if you need the photos or links you have to tweak it as per.
> 4. From my observations and testing, the workflow is around **70-75% accurate** so its advisable to use a more powerful AI model which suits your task (I have used 'nvidia/nemotron-3.5-lightning:free' by openrouter).  
> 5. To enable the **Google Sheet API**, it would have to enable it from the [Google Cloud](https://cloud.google.com), search for google sheets and enable it from there.
> 6. Remember to save your **Accounts Client Id** and **Clint Secret** to a safe place.

<br>

# 🗒️ References

I will add more of my workflows in the future as i am working on them. Here are some links which would help you in your AI Automation Journey as well: 

- [Zie619 Workflows](https://github.com/Zie619/n8n-workflows)
- [Nate Herk](https://www.youtube.com/@nateherk)
- [Zero2Launch](https://github.com/Zero2Launch)
- Also a huge help from the official <a href="https://n8n.io/">n8n</a> website as they have a great community and research papers regarding the topics.

<br>

# → License

This Project is licensed under [MIT License](https://github.com/Percedal15019/AI-Automation/blob/main/LICENSE)
