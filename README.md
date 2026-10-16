<div align="center">

# Hey there, I'm John Ray Abenasa

### Full-Stack Developer · Philippines 🇵🇭

*Building secured, scalable apps and pixel-perfect interfaces.*

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ray-abenasa.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/john-ray-abenasa)
[![Twitter/X](https://img.shields.io/badge/Twitter%2FX-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Gr3yCryptO)

</div>

---

## About Me

I'm a full-stack developer who loves solving real-world problems with code. I believe in clean architecture and great user experience to create software that not only works - but delights.

I specialize in building end-to-end systems: from designing secured and scalable backends and managing databases, to crafting responsive, performant frontends. I obsess over code quality, developer experience, and shipping things that actually work.

When I'm not coding, I'm writing about what I've learned and creating solutions for recurring problems.

- Currently working on full-stack web applications
- Always learning and improving my craft
- Fueled by **∞ black coffee**
- Based in the Philippines

---

## ⭐ Spotlight: Nexus Gate Attendance System

> **My first full-stack web app, designed and built entirely by myself.**

**Nexus Gate** is a production-ready attendance system for educational institutions. It uses rotating QR codes, multi-frame liveness checks, and signed scan certificates to stop proxy and photo-based cheating, even on unreliable campus WiFi.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-nexus--gate--web.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://nexus-gate-web.vercel.app)
[![Source Code](https://img.shields.io/badge/Source%20Code-nexus--gate--web-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SketchyXenon/nexus-gate-web)

**Highlights**

- **Anti-cheating QR attendance:** 2 FPS rotating QR codes with sub-frame HMACs. A single photo is rejected because students must capture 3 or more consecutive frames.
- **Signed scan certificates:** Each scan is bound to the student's device with Ed25519 signatures, which blocks tampering and proxy scanning.
- **Offline-first:** Scans made in a WiFi dead zone are saved locally and stay valid when synced within 15 minutes.
- **Role-based access:** Admin, Organizer, and Student roles with server-enforced authorization.
- **Secure authentication:** Passkeys (WebAuthn), brute-force lockout, tiered rate limiting, and session timeout.
- **Well tested:** 530 unit and integration tests, plus an endpoint authorization scanner and an end-to-end browser suite.

**Built with:** Next.js, React, TypeScript, Prisma, Tailwind CSS, shadcn/ui, TanStack Query, Supabase Auth, TiDB Serverless, Ably, Vitest

**Docs:** [Architecture and Security](https://github.com/SketchyXenon/nexus-gate-web/blob/main/ARCHITECTURE-SECURITY.md) · [Full Documentation](https://github.com/SketchyXenon/nexus-gate-web/blob/main/DOCUMENTATION.md) · [Deployment Guide](https://github.com/SketchyXenon/nexus-gate-web/blob/main/DEPLOYMENT-GUIDE.md)

---

## Tech Stack

**Frontend**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-FF6C37?style=flat-square&logo=postman&logoColor=white)

**Database**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**DevOps & Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Featured Projects

| Project | Description | Stack |
|--------|-------------|-------|
| ⭐ [**Nexus Gate**](https://github.com/SketchyXenon/nexus-gate-web) ([demo](https://nexus-gate-web.vercel.app)) | **My first full-stack web app.** Attendance system with anti-cheating QR codes, signed scan certificates, and offline-first scanning | Next.js, React, TypeScript, Prisma |
| [ctu-danao-event-reg-management-sys](https://github.com/SketchyXenon/ctu-danao-event-reg-management-sys) | ERMS webapp with student, organizer, and admin portals, waitlists, audit logging, 2FA, and passkeys | PHP, MySQL, JavaScript |
| [argon-password-hasher](https://github.com/SketchyXenon/argon-password-hasher) | Production-grade password hasher using native Argon2id for high-security hashing | Java |
| [CSS Effects](https://ray-abenasa.vercel.app) | Dependency-free CSS designs and animations for beginner web developers | Next.js, Tailwind CSS, Vanilla CSS |
| [Pixel Cipher Game](https://ray-abenasa.vercel.app) | Retro pattern-recognition game for the browser | Web |
| [my-portfolio](https://github.com/SketchyXenon/my-portfolio) | My personal portfolio showcasing my work and skills | JavaScript |

More projects and live demos on my portfolio: **[ray-abenasa.vercel.app](https://ray-abenasa.vercel.app)**

---

## Get in Touch

Whether you have a project in mind, a role to fill, or just want to talk tech - my inbox is always open.

🌐 [ray-abenasa.vercel.app](https://ray-abenasa.vercel.app)

---

<div align="center">

*© 2026 SketchyXenon · Built with coding styles :)*

</div>
