RF SUPER AI — Beginner setup (Hindi/Hinglish)

PROJECT MEIN KYA HAI?
- Mobile-friendly website UI
- Offline basic replies: greeting, date, time, simple maths
- Optional online AI via a private server API key
- Coding Tutor, Study Helper, Idea Lab quick prompts

IMPORTANT:
1. API key ko public/index.html mein kabhi mat daalna.
2. .env.example ko copy karke .env banao; apni private API key sirf server ke .env mein rakho.
3. .env ko GitHub par upload mat karna. .gitignore already includes .env.
4. Online API provider ki age rules, terms, and usage limits follow karo; kisi trusted adult ki help lo if account creation/payment is required.

RUN ON A COMPUTER:
1. Node.js install karo.
2. ZIP extract karo.
3. Project folder mein terminal kholo.
4. Run: npm install
5. .env.example ko .env naam se copy karo.
6. .env mein AI_API_KEY set karo. API key chat mein share mat karo.
7. Run: npm start
8. Browser mein http://localhost:3000 kholo.

ANDROID / PYDROID NOTE:
Ye Node.js backend project hai, Pydroid 3 mein direct HTML file kholne se online AI ka backend nahi chalega.
Mobile par offline UI test karne ke liye public/index.html browser mein kholo. Online AI ke liye backend ko supported hosting ya computer par run karna hoga, phir website ko us server se serve karo.

ABHI KYA KAAM KARTA HAI?
- Offline: greeting, date, time, simple arithmetic, basic help response.
- Online: server + valid provider API key configure hone ke baad.

NEXT UPGRADES:
Voice input, chat history save, image generation provider, PWA install support, and richer offline knowledge.
