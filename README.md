<div align="center">

<br />

# 🏛️ ShanGroup

### _A Dubai real-estate platform in three languages_

<br />

![Next.js](https://img.shields.io/badge/Next.js-16-0A0A0B?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-0A0A0B?style=flat-square&logo=react&logoColor=white)
![next-intl](https://img.shields.io/badge/next--intl-EN%20AR%20RU-555555?style=flat-square)
![Express](https://img.shields.io/badge/Express-5-555555?style=flat-square&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-Blog%20bot-0A0A0B?style=flat-square&logo=python&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-Ready-555555?style=flat-square&logo=netlify&logoColor=white)

<br />

> A large real-estate website for the UAE: property catalogue, districts, developers, visas,
> mortgage and investment tools, in **English, Arabic and Russian**, with a small AI pipeline
> that writes blog articles.

<br />

</div>

---

## ✨ Features

- **🏠 Catalogue** — apartments, villas, penthouses, townhouses, waterfront, off-plan and ready homes
- **🗺️ All seven emirates** — a page for each one, plus communities on a map
- **📊 Investor tools** — ROI calculator, flip and short-rent calculators, district comparison
- **🛂 Guides** — golden visa, investor visa, mortgage, instalments and tax
- **📰 Articles and blog** — with authors, an audio player and top articles
- **❤️ Favorites** — keep the properties you like
- **🤖 Blog bot** — analyst, writer and designer scripts that prepare an article

---

## 🧰 Tools & Tech Stack

| Layer             | Tools                                                        |
| ----------------- | ------------------------------------------------------------ |
| **Frontend**      | Next.js 16 (App Router), React 19, CSS Modules               |
| **Languages**     | `next-intl`                                                  |
| **Maps & Motion** | Leaflet, Framer Motion, Swiper                               |
| **Forms**         | React Hook Form, Zod                                         |
| **Backend**       | Node.js, Express 5, MongoDB, Meilisearch, Cloudinary, Resend |
| **Blog bot**      | Python, Claude, Stability AI, Cloudinary                     |
| **Hosting**       | Netlify config for the frontend                              |

---

## 📁 Project Structure

```
uae-shangroup/
├── frontend/src/
│   ├── app/(routes)/      # Pages and URLs
│   ├── Pages/             # Page sections and components
│   ├── data/i18n/         # Texts in en, ar and ru
│   └── styles/            # Variables and global styles
├── backend/
│   ├── index.js           # Express server
│   └── config/            # Database, search and image setup
├── blog_bot/
│   ├── pipeline.py        # Runs the whole process
│   ├── analyst_bot.py     # Collects facts
│   ├── writer_bot.py      # Writes the article
│   └── designer_bot.py    # Makes the pictures
└── package.json           # Runs frontend and backend together
```

---

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/KausarShangareeva/uae-shangroup.git
cd uae-shangroup
```

**2. Install dependencies**

```bash
npm install
npm install --prefix frontend
npm install --prefix backend
```

**3. Configure environment variables**

```bash
cp backend/.env.example backend/.env
cp blog_bot/.env.example blog_bot/.env   # only for the blog bot
```

**4. Run frontend and backend**

```bash
npm run both
```

Open **http://localhost:3000**

---

## 🤖 Blog Bot

```bash
cd blog_bot
pip install -r requirements.txt

# One article
python pipeline.py write --topic "Your topic" --publish

# Several articles from a file
python pipeline.py batch --topics topics.txt --publish
```

---

## 🚧 Status

Work in progress. The frontend shows content from JSON files; the backend starts and has its setup files, but the API routes are not added yet.

---

<div align="center">

<br />

Built for homes under the sun 🏛️

</div>
