## Prerequisites
Before setting up your local environment, ensure you have:

- `Python` >=3.12
- `Poetry` >=2.1
- `Docker`
- `Docker Compose`
- [LLama Cloud API key](https://docs.cloud.llamaindex.ai/api_key)
- [OpenAI API key](https://help.openai.com/en/articles/4936850-where-do-i-find-my-openai-api-key)

## How to setup the local environment

1. Add the LLama Cloud and OpenAI API keys in `.env` file.
2. Initialize the app by running the following command in the root:

```bash
docker compose up 
```

You should be able to interact with the app after docker compose spin up. 

- **Backend/FastAPI** is running in the **port 8000**
- **Frontend/Streamlit** is running in the **port 8501**