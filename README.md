# Mobile Application Development: Assignments 1 to 4

**Course:** Mobile Application Development (Fall 2026), Abasyn University Islamabad Campus  
**Instructor:** Dr. Sadaf Tanvir  
**Student:** Roman Uddin (Roll No. 7994)

| Assignment | Folder | What it contains |
|---|---|---|
| **1** | [A1](A1/) | Savoria restaurant app, frontend only (React Native, Expo). [SRS](A1/A1/SRS.pdf), [UML diagrams](A1/A1/UML/), [demo video](https://drive.google.com/file/d/1lj2anYLSFrVmAn7Emsj3wZtTz-Sit8xK/view?usp=sharing) |
| **2** | [A2](A2/) | The same app with an Express server and MongoDB. [Updated SRS](A2/A2/SRS_v2.pdf), [Postman collection](A2/A2/restaurant-api.postman_collection.json), [test screenshots](A2/A2/screenshots/) |
| **3** | [A3](A3/) | Family restaurant app (Expo, Express, SQLite). [Part A: business comparison](A3/Part_A_Business_Comparison.md), [Part B: app](A3/README.md), [Part C: pitch plan](A3/Part_C_Pitch_Plan.md), [Part D: freelancing guide](A3/Part_D_Freelancing_Guide.md) |
| **4** | [A4](A4/) | Freelancing profiles and proposals. [Overview and profile links](A4/README.md), [send log](A4/send-log.md), [screenshots](A4/screenshots/) |

## How to run

Each app runs on its own from its folder. Full steps are in each folder's README.

| Assignment | Server | App |
|---|---|---|
| 1 | Not needed | `cd A1`, `npm install`, `npx expo start` |
| 2 | `cd A2/server`, `npm install`, create `.env` from `.env.example`, `npm run seed`, `npm run dev` | `cd A2`, `npm install`, `npx expo start` |
| 3 | `cd A3/server`, `npm install`, `node server.js` (Node.js 22.5 or newer) | `cd A3/app`, `npm install`, `npx expo start` |

## Original repositories

- Assignments 1 and 2: [restaurant-app-mvp](https://github.com/Romee-1018/restaurant-app-mvp). `A1` is the version from 30 September 2026, before the Assignment 2 work started. `A2` is the final version.
- Assignments 3 and 4: [family-restaurant-app](https://github.com/Romee-1018/family-restaurant-app)

The commit history of the original repositories is kept in this one.
