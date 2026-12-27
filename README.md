<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="SmartCSE API: Early Version cover with a sample of its code">

# SmartCSE API: Early Version

**The first, single-file version of the SmartCSE API**

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white" alt="Cloudinary">

<a href="https://smart-cse-backedn-repo.vercel.app"><b>Live API</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/smart-cse"><b>smart-cse</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/smart-cse-backend"><b>smart-cse-backend</b></a>

</div>

---

## The app it powers

Screens from the SmartCSE web app, which uses this API.

<table>
<tr>
<td width="50%"><img src="docs/images/screen-1.webp" alt="Home page"><br><sub>Home page</sub></td>
<td width="50%"><img src="docs/images/screen-2.webp" alt="What students and teachers get"><br><sub>What students and teachers get</sub></td>
</tr>
</table>

## Features

- Users, sign-in and roles for students, teachers and admins
- Courses, class routines and attendance
- Results and transcripts with CGPA
- Feedback, faculty list and site settings
- Image uploads to Cloudinary

> The modular version that replaced this one is [smart-cse-backend](https://github.com/imamhossenbu/smart-cse-backend).

## Run locally

```bash
git clone https://github.com/imamhossenbu/smart-cse-backedn-repo.git
cd smart-cse-backedn-repo
```

Create a `.env` file with your own values:

```env
PORT=
NODE_ENV=
DB_USER=
DB_PASS=
JWT_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

Then start it:

```bash
npm install
npm run dev
```
