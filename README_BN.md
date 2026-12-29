# NEXORA Backend — Render Deploy

## GitHub-এ আপলোড
এই ZIP Extract করে এর ভেতরের `package.json`, `server.js`, `.env.example`, `.gitignore`, `README_BN.md` ফাইলগুলো repository-র root-এ আপলোড করুন। `public/` ফোল্ডার লাগবে না, কারণ frontend Netlify-তে আছে।

## Render সেটিংস
- Runtime: Node
- Branch: main
- Root Directory: ফাঁকা
- Build Command: `npm install`
- Start Command: `npm start`
- Instance: Free (যদি আপনার অ্যাকাউন্টে পাওয়া যায়)

## Environment Variables
Render → Service → Environment:
- `OPENAI_API_KEY`: আপনার নিজের OpenAI API key
- `OPENAI_MODEL`: `gpt-5-mini`
- `FRONTEND_ORIGIN`: `https://lucent-daifuku-3d7467.netlify.app`

API key কখনো GitHub-এ বা browser HTML-এ দেবেন না। OpenAI API usage সাধারণত paid; free quota নিশ্চিত নয়।

## API
- `GET /api/health`
- `POST /api/ai/chat` JSON body: `{"url":"https://example.com","question":"এই ওয়েবসাইট কী করে?","language":"bn"}`

এটি একটি প্রাথমিক backend starter। এতে user login, persistent database, production monitoring বা পূর্ণ SEO crawler নেই। Public deployment-এর আগে security review ও usage controls যোগ করুন।
