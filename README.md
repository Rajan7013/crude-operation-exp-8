# Student Dashboard CRUD (Angular + Node + MongoDB)
## Exact folders, files, and commands students must create

---

## 0) Create main project folder

```bash
mkdir student-dashboard
cd student-dashboard
```

---

## 1) Backend setup (Node.js + Express + MongoDB)

## 1.1 Create backend folder and install packages
```bash
mkdir backend
cd backend
npm init -y
npm install express mongoose cors dotenv
npm install -D nodemon
```

---

## 1.2 Backend folders to create

Inside `backend/`, create:

- `models/`
- `controllers/`
- `routes/`

You can create manually in VS Code or with terminal:

```bash
mkdir models controllers routes
```

---

## 1.3 Backend files to create

Inside `backend/`, create these files:

- `.env`
- `server.js`
- `models/Student.js`
- `controllers/studentController.js`
- `routes/studentRoutes.js`

---

## 1.4 Update `backend/package.json`

Replace with:

```json
{
	"name": "backend",
	"version": "1.0.0",
	"description": "Student Dashboard Backend",
	"main": "server.js",
	"scripts": {
		"dev": "nodemon server.js",
		"start": "node server.js"
	},
	"keywords": [],
	"author": "",
	"license": "ISC",
	"type": "commonjs",
	"dependencies": {
		"cors": "^2.8.5",
		"dotenv": "^16.4.5",
		"express": "^4.19.2",
		"mongoose": "^8.6.1"
	},
	"devDependencies": {
		"nodemon": "^3.1.4"
	}
}
```

---

## 1.5 Add env values

File: `backend/.env`

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/student_dashboard
```

---

## 1.6 Run backend

```bash
cd backend
npm run dev
```

Backend URL: `http://localhost:5000`

---

## 2) Frontend setup (Angular)

Go back to root folder (`student-dashboard`) first:

```bash
cd ..
```

(If already in root, no need.)

---

## 2.1 Create Angular frontend app

```bash
ng new frontend --routing --style=css
```

Choose:
- SSR/SSG? -> **No**
- AI tools config? -> **None**

---

## 2.2 Frontend folders/files Angular will auto-create

Main folder:
- `frontend/`

Important generated path:
- `frontend/src/app/`

---

## 2.3 Additional frontend files students need to create

Inside `frontend/src/app/` create:

- `components/student-dashboard/`
- `services/`

Then create:

- `components/student-dashboard/student-dashboard.component.ts`
- `components/student-dashboard/student-dashboard.component.html`
- `components/student-dashboard/student-dashboard.component.css`
- `services/student.service.ts`

Use commands inside `frontend` folder:

```bash
cd frontend
ng generate component components/student-dashboard
ng generate service services/student
```

---

## 2.4 Frontend files students need to edit

- `src/app/app.routes.ts`
- `src/app/app.config.ts`
- `src/app/app.html` (or app.component.html depending Angular version)
- `src/main.ts`
- `src/app/components/student-dashboard/student-dashboard.component.ts`
- `src/app/components/student-dashboard/student-dashboard.component.html`
- `src/app/components/student-dashboard/student-dashboard.component.css`
- `src/app/services/student.service.ts`

---

## 2.5 Run frontend

```bash
cd frontend
ng serve
```

Frontend URL: `http://localhost:4200`

---

## 3) Final project structure (what students should have)

```text
student-dashboard/
├─ backend/
│  ├─ .env
│  ├─ package.json
│  ├─ server.js
│  ├─ models/
│  │  └─ Student.js
│  ├─ controllers/
│  │  └─ studentController.js
│  └─ routes/
│     └─ studentRoutes.js
└─ frontend/
	 ├─ package.json
	 ├─ angular.json
	 └─ src/
			├─ main.ts
			└─ app/
				 ├─ app.config.ts
				 ├─ app.routes.ts
				 ├─ app.html (or app.component.html)
				 ├─ components/
				 │  └─ student-dashboard/
				 │     ├─ student-dashboard.component.ts
				 │     ├─ student-dashboard.component.html
				 │     └─ student-dashboard.component.css
				 └─ services/
						└─ student.service.ts
```

---

## 4) Run both together (2 terminals)

### Terminal 1 (backend):
```bash
cd student-dashboard/backend
npm run dev
```

### Terminal 2 (frontend):
```bash
cd student-dashboard/frontend
ng serve
```

---

## 5) Important note (common mistake)

If students are already inside `frontend` and run `ng new frontend`, it creates nested folder (`frontend/frontend`).

To avoid that:
- Run `ng new frontend` only from project root `student-dashboard/`.
