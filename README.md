# httpbin on Vercel

This repository deploys [httpbin](https://httpbin.org/) as a Python serverless function on Vercel.

## Project structure

- `api/index.py`: Vercel function entrypoint exposing the httpbin WSGI app.
- `requirements.txt`: Python dependencies for the deployment.
- `vercel.json`: Runtime and route configuration.

## Deploy

1. Import this repository into Vercel.
2. Keep the default framework setting as **Other**.
3. Deploy.

All paths are routed to the function, so endpoints like `/get`, `/post`, and `/status/418` work after deployment.

## Local test (optional)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -c "from httpbin.core import app; app.run(port=8000)"
```

Then browse to http://127.0.0.1:8000/get.
