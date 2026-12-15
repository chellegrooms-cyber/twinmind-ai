# Deployment: Render (instead of Railway)

This package is configured for Render using Docker and a persistent disk.

1. Put the contents of this project in a private GitHub repository. Do not add a `.env` file or API keys.
2. In Render, choose **New +** → **Blueprint** and connect the repository.
3. Render reads `render.yaml` and proposes an always-on Starter web service plus a 1 GB persistent disk. Review the paid monthly cost shown by Render before creating it.
4. Create the service. In its Environment settings, enter `ADMIN_PASSWORD`, `OPENAI_API_KEY`, and `GEMINI_API_KEY`. Keep the generated `SESSION_SECRET` private. Do not paste secrets into GitHub or chat.
5. Wait for the deployment and open the generated `onrender.com` address. Sign in with the admin password.
6. Start with the worker paused. Confirm the dashboard and `/health` work, then start it and inspect the first two turns. Pause it if either API reports an error or costs are higher than expected.

The Blueprint mounts persistent storage at `/data` and sets `DATABASE_PATH=/data/twinmind.db`, so the SQLite database survives ordinary redeploys. Do not remove the disk if you want to keep the transcript and memory.

## Before creating the service
- Verify your OpenAI API project has access to `gpt-6.3-astra`; change `OPENAI_MODEL` in Render if necessary.
- Verify `gemini-2.5-flash` is available to your Google AI Studio project.
- Review the Render plan and disk charges. An always-on paid service is required for continuous autonomous operation.
- Keep the repository private. Store provider keys only in Render's environment settings.
