# httpbin on Vercel (Docker)

This project deploys `httpbin` to Vercel using a container image.

## Files

- `Dockerfile.vercel`: Vercel container entrypoint (required filename)
- `vercel.json`: Minimal project config; Vercel auto-routes traffic to the container image

## Deploy

1. Install Vercel CLI:

	```bash
	npm i -g vercel
	```

2. Deploy from this directory:

	```bash
	vercel deploy
	```

3. Test endpoints, for example:

	- `/get`
	- `/anything`
	- `/headers`

## Local test

Run with Vercel + Docker:

```bash
vercel dev
```

This requires Docker Desktop (or Docker Engine) running locally.
