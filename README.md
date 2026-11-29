<h1 align="center">Hi, I'm Manoj Pandi 👋</h1>

<p align="center">
  <b>Full Stack Developer · Healthcare Products · Developer Tools</b><br/>
  I build software that solves real-world problems, from hospital systems at work to code-analysis tools on the side.
</p>

<p align="center">
  <a href="https://linkedin.com/in/a-manoj-pandi"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://manojpandi-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://leetcode.com/u/manoj461401/"><img src="https://img.shields.io/badge/LeetCode-471%2B_Solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" /></a>
  <a href="mailto:manoj461401@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

### 🧑‍💻 About Me

- 💼 Full Stack Developer at **GegoSoft Technologies**, building **5 independently deployable healthcare products** (HMS with EHR, Blood Bank, Pharmacy, Laboratory, Inventory)
- 🔐 Implemented **role-based access control** across all 5 products and **Razorpay** payments in the HMS
- ⚡ Cut redundant API calls by **35%**, component render time by **30%** and **LCP** by **25%** on clinical dashboards
- 🔍 Building developer tools with **static analysis (Babel AST)**, starting with UpgradeLens
- 🎯 Open to full-stack roles at **product-based companies**

### 📊 By the Numbers

| 🏥 Healthcare products | ⚡ API calls cut | 🚀 LCP reduced | 🎯 UpgradeLens precision | 🧩 LeetCode |
| :---: | :---: | :---: | :---: | :---: |
| 5 | 35% | 25% | 92.8% | 471+ solved |

---

### 🛠️ Tech Stack

**Languages**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend & Databases**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Integrations & Tools**

![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

---

### 🚀 Featured Projects

#### 🔍 [UpgradeLens: Dependency Upgrade Analyzer](https://upgradelens.vercel.app/) · [Source](https://github.com/manoj-pandi/upgradelens)
> Scans any public GitHub repo and pinpoints every line that breaks in an Express 4 → 5 upgrade, with a copy-ready fix.

- Upgrade bots like Dependabot bump versions but never show which code breaks, so Express 5 upgrades fail silently
- Built **13 context-aware Babel AST rules**, GitHub REST API ingestion, a race-safe commit-pinned MongoDB cache and a TTL-indexed rate limiter, covered by **104 Vitest tests**
- **92.8% precision** (100% on high-confidence findings) across **20 open-source repos**, **77%** fewer false positives
- Cut scan-to-report latency by **53%** (10.3 s → 4.8 s) by co-locating serverless functions with the database

`Next.js` `TypeScript` `Node.js` `Babel AST` `MongoDB` `Zod` `Vitest` `Vercel`

#### 🏥 [BookMyDoctor: Doctor Appointment Booking](https://book-my-doctor-one.vercel.app/)
> Healthcare booking platform with role-based access, scheduling and online payments.

- Role-based authentication for Patients, Doctors and Admins with JWT and bcrypt
- **Razorpay** payments with server-side validation and error handling
- **100/100 Best Practices** and **88/100 Accessibility** on Lighthouse through semantic HTML and security headers

`React` `Node.js` `Express.js` `MongoDB` `Razorpay` `Cloudinary` `JWT` `Tailwind CSS`

#### 🤖 [BlogGeniX: AI-Powered Blogging Platform](https://blog-genix.vercel.app/)
> MERN blogging platform with Google Gemini for content generation.

- Integrated **Google Gemini** to generate blog drafts, summaries and writing suggestions
- Admin dashboard for post management, comment moderation and analytics
- Image delivery through the **ImageKit** CDN; frontend on Vercel and backend on Render with Git-based deploys

`React` `Node.js` `Express.js` `MongoDB` `Google Gemini` `ImageKit` `JWT` `Vite`

#### 💬 [ChatApp: Real-Time Messaging](https://chat-app-sigma-snowy.vercel.app/)
> Real-time chat built on Socket.IO.

- Socket.IO rooms with auto-reconnect for reliable message delivery
- JWT-secured REST APIs with MongoDB message persistence and environment-based CORS policies

`React` `Socket.IO` `Node.js` `Express.js` `MongoDB` `JWT`

**More:** [Text-to-Image SaaS](https://texts-to-images.netlify.app/) (OpenAI image generation with Razorpay credits) · [Travellers' Tales](https://travellers-tales-a79a3.web.app/) (Firebase travel community)

---

<p align="center">
  <i>Open to full-stack roles. Reach me at <a href="mailto:manoj461401@gmail.com">manoj461401@gmail.com</a></i>
</p>
