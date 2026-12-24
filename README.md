# DeepSeek AI

React, Vite, Tailwind CSS, React Router and Axios in the browser. Express, Mongoose, MongoDB, bcrypt and JWT on the server. The OpenAI JavaScript SDK calls Groq's compatible endpoint. The default model is openai/gpt-oss-20b. The app name is inherited from the original project.

## Start on your computer

1. Install **Node.js 24** with npm. Unzip the source and open a terminal in the folder containing this README.
2. Save your private configuration as **backend/.env**. If you received a separate private settings ZIP, extract it into the same parent directory as the source ZIP. Both archives have the same Deepseek-Ai folder at the top. Confirm that backend/.env is beside backend/.env.example. Alternatively copy backend/.env.example to backend/.env, then set GROQ_API_KEY to your own key from https://console.groq.com/keys. Do not include quotes or spaces inside the key.
3. Run these commands from the root, one at a time.

~~~sh
npm run setup
npm start
~~~

4. Open **http://127.0.0.1:4002** and choose **Create account**. Register, then sign in. Use Enter to send and Shift+Enter for a new line. Press Ctrl+C in the terminal to stop the server.

The first launch without MONGO_URL downloads a real local MongoDB binary (about 96 MB on Linux) using mongodb-memory-server-core. Allow time for this download. It binds to loopback and stores your data in backend/.data. Use this mode only on a trusted development machine. MongoDB 8 needs a supported operating system and CPU. If downloads are blocked or your machine is unsupported, use a local MongoDB service or Atlas by setting MONGO_URL, including a database name. For example, use mongodb://127.0.0.1:27017/deepseek with a local MongoDB service already running.

If JWT_PASSWORD is blank, local startup generates an ephemeral secret. That signs you out on restart but preserves accounts and chats. Set a long random JWT_PASSWORD to retain sign-in across restarts. Production requires a stable secret of at least 32 characters.

## Publish the website on Render

The simplest deployment serves the React build and API on one HTTPS origin. This avoids cross-site cookie problems. Vercel is optional.

1. Rotate any previously shared Groq or database credentials. Create a MongoDB Atlas database user with read/write access to just your app database. Copy its connection string and include the database name before the query string. Percent-encode special characters in the password. Allow the Render service's outbound network addresses in Atlas.
2. Put **only the source archive contents** in your GitHub repository. Put render.yaml and package.json at the repository root. Never commit backend/.env, .data, node_modules or the private settings ZIP.
3. In Render, create a Blueprint from that repository using render.yaml. Set GROQ_API_KEY and MONGO_URL in Render's private configuration. The blueprint generates JWT_PASSWORD. If the free instance type is unavailable, choose a supported plan after checking costs.
4. Wait for the health check at /healthz to show ready. Open your Render HTTPS address, create an account and send a test message. If Atlas denies the first connection, update its network access list with your service's outbound addresses and redeploy.
5. Before sharing the URL, check Groq quotas and spending limits. Anyone who registers can use your server's Groq quota. Rate limits are in-memory per server process. Set provider-side limits before opening public signup to heavy traffic. Render cold starts and provider rate limits can affect response time.

For manual deployment use Node 24 with the build and start commands in render.yaml. Set NODE_ENV=production, JWT_PASSWORD, MONGO_URL and GROQ_API_KEY. Set TRUST_PROXY=1 only behind a trusted single reverse proxy that sets the forwarded headers. The hosting service normally provides PORT. The default port is 4002. Use a new signing secret for each deployment. One way to generate it locally is:

~~~sh
node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
~~~

### Optional Vercel frontend and Render backend

After deploying the backend, replace https://replace-with-your-render-service.invalid in frontend/vercel.json with your real Render HTTPS origin. Set the Vercel root directory to frontend and choose the Vite preset. Set FRONTEND_URL on Render to the exact public Vercel origin, including https:// and no path. Redeploy. The Vercel rewrite proxies /api so the browser uses same-origin cookies. No Groq, signing or database secrets belong in Vercel's client environment. Test sign-in and refresh on the public domain. Leave FRONTEND_URL unset for the single-service setup.

## Using chat

- Start a new chat, send a question, reopen earlier chats, search **titles**, rename and delete. Each account has its own history.
- Detailed mode requests a longer answer. It may consume more tokens. You can attach small text, code, JSON, Markdown or CSV files. The client reads the file as text and includes it with your message. There is no binary upload, live web search or PDF analysis.
- Prompts, file text and answers are saved in MongoDB. The current question and up to eight recent complete turns within a 16,000-character window are sent to Groq. Do not send passwords, keys or sensitive files. Each message including attachments is limited to 8,000 characters. Start a new chat after 100 turns.
- Change GROQ_MODEL to another supported Groq chat model if needed. Restart the backend after changing environment variables. The app shows a pending state and then the full response.
- Original accounts with lowercase email addresses and bcrypt password hashes use the existing users collection when connected to the same database. Conversations use a new conversations collection. Old standalone prompts and browser-only chats are not imported. Clear old site data on shared devices after preserving any earlier local history you want to keep.

## Development and checks

- Run npm run setup after changing dependencies. Run npm run build after changing frontend code and restart the server. For hot reload, run npm start and npm run dev in separate terminals. Vite proxies /api to the default backend port.
- npm test runs backend integration tests against an isolated MongoDB process with simulated model replies, then runs ESLint. It never uses your application database.
- npm run test:live --prefix backend makes one small request to Groq using the configured key. It may use quota. It prints no keys.
- npm audit --prefix backend and npm audit --prefix frontend check dependency advisories.
- For a fresh database use a new database name in MONGO_URL. Do not remove .data unless you intend to erase local development data.

## Troubleshooting

- Missing GROQ_API_KEY means the backend could not find a configured key. Verify the file is backend/.env, not .env.txt, or use host environment variables.
- For a model error, check the live test, your account's available models and remaining quota. A failed request leaves your draft available for retry.
- A 403 during sign-in can mean the public domain, proxy or FRONTEND_URL is inconsistent. In production use HTTPS. Avoid mixing localhost and 127.0.0.1.
- An empty UI or a 404 at / usually means the frontend hasn't been built. Run npm run setup from the root before launching.
