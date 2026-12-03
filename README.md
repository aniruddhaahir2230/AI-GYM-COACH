# AI Gym Coach

## Deploy to Render

1. Push this repository to GitHub.
2. In Render, choose **New > Blueprint** and select the repository.
3. Render will detect `render.yaml` and build the Docker image.
4. In the Render environment settings, add `GROQ_API_KEY` for optional AI voice coaching.
5. Optionally set `RTC_ICE_SERVERS` to a JSON array containing STUN/TURN server configuration.

Example TURN configuration:

```json
[{"urls":["turn:your-turn-server:3478"],"username":"user","credential":"password"}]
```

The app runs on the port supplied by Render. SQLite data is stored at `/data/data.db`; add a
Render persistent disk mounted at `/data` if workout history must survive deployments and restarts.

## Run locally

```powershell
cd "Main App"
python -m pip install -r requirements.txt
streamlit run main.py
```

Set `GROQ_API_KEY` in the environment or in `Main App/.streamlit/secrets.toml` to enable
AI coaching:

```toml
GROQ_API_KEY = "your-key"
```