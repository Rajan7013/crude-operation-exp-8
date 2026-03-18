# Project Setup and Code Reference

This document contains:
1. Full copy of current README.md
2. Complete current code snapshot (backend + frontend core files)
3. CMD commands to create folders and files for backend and frontend

---

## A) Full Copy of README.md

```md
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
```

---

## B) CMD Commands to Create Folders and Files

Use Command Prompt (cmd.exe), not PowerShell.

### 1) Create project root and backend

```cmd
mkdir student-dashboard
cd student-dashboard
mkdir backend
cd backend
npm init -y
npm install express mongoose cors dotenv
npm install -D nodemon
mkdir models controllers routes
type nul > .env
type nul > server.js
type nul > models\Student.js
type nul > controllers\studentController.js
type nul > routes\studentRoutes.js
```

### 2) Create frontend and Angular artifacts

```cmd
cd ..
ng new frontend --routing --style=css
cd frontend
ng generate component components/student-dashboard
ng generate service services/student
```

### 3) Run backend and frontend in 2 terminals

Terminal 1:
```cmd
cd student-dashboard\backend
npm run dev
```

Terminal 2:
```cmd
cd student-dashboard\frontend
ng serve
```

---

## C) Complete Current Code Snapshot (Real Code)

### backend/package.json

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
    "cors": "^2.8.6",
    "dotenv": "^17.3.1",
    "express": "^5.2.1",
    "mongoose": "^9.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.1.14"
  }
}
```

### backend/.env

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/student_dashboard
```

### backend/server.js

```js
const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");
require("dotenv").config();

const studentRoutes = require("./routes/studentRoutes");

const app = express();

app.use(cors());
app.use(express.json());

app.use("/api/students", studentRoutes);

mongoose
    .connect(process.env.MONGO_URI)
    .then(() => {
        console.log("MongoDB connected");
        app.listen(process.env.PORT, () =>
            console.log(`Server running on port ${process.env.PORT}`)
        );
    })
    .catch((err) => console.error("DB connection error:", err));
```

### backend/models/Student.js

```js
const mongoose = require("mongoose");

const studentSchema = new mongoose.Schema(
    {
        name: { type: String, required: true },
        email: { type: String, required: true, unique: true },
        course: { type: String, required: true },
        age: { type: Number, required: true }
    },
    { timestamps: true }
);

module.exports = mongoose.model("Student", studentSchema);
```

### backend/controllers/studentController.js

```js
const Student = require("../models/Student");

// CREATE
exports.createStudent = async (req, res) => {
    try {
        const { name, email, course, age } = req.body;
        const student = await Student.create({ name, email, course, age });
        res.status(201).json(student);
    } catch (error) {
        res.status(400).json({ message: error.message });
    }
};

// READ ALL
exports.getStudents = async (req, res) => {
    try {
        const students = await Student.find().sort({ createdAt: -1 });
        res.status(200).json(students);
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
};

// READ ONE
exports.getStudentById = async (req, res) => {
    try {
        const student = await Student.findById(req.params.id);
        if (!student) return res.status(404).json({ message: "Student not found" });
        res.status(200).json(student);
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
};

// UPDATE
exports.updateStudent = async (req, res) => {
    try {
        const updated = await Student.findByIdAndUpdate(req.params.id, req.body, {
            new: true,
            runValidators: true
        });
        if (!updated) return res.status(404).json({ message: "Student not found" });
        res.status(200).json(updated);
    } catch (error) {
        res.status(400).json({ message: error.message });
    }
};

// DELETE
exports.deleteStudent = async (req, res) => {
    try {
        const deleted = await Student.findByIdAndDelete(req.params.id);
        if (!deleted) return res.status(404).json({ message: "Student not found" });
        res.status(200).json({ message: "Student deleted successfully" });
    } catch (error) {
        res.status(500).json({ message: error.message });
    }
};
```

### backend/routes/studentRoutes.js

```js
const express = require("express");
const router = express.Router();
const studentController = require("../controllers/studentController");

router.post("/", studentController.createStudent);
router.get("/", studentController.getStudents);
router.get("/:id", studentController.getStudentById);
router.put("/:id", studentController.updateStudent);
router.delete("/:id", studentController.deleteStudent);

module.exports = router;
```

### frontend/package.json

```json
{
  "name": "frontend",
  "version": "0.0.0",
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  },
  "prettier": {
    "printWidth": 100,
    "singleQuote": true,
    "overrides": [
      {
        "files": "*.html",
        "options": {
          "parser": "angular"
        }
      }
    ]
  },
  "private": true,
  "packageManager": "npm@11.6.1",
  "dependencies": {
    "@angular/common": "^21.1.0",
    "@angular/compiler": "^21.1.0",
    "@angular/core": "^21.1.0",
    "@angular/forms": "^21.1.0",
    "@angular/platform-browser": "^21.1.0",
    "@angular/router": "^21.1.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  },
  "devDependencies": {
    "@angular/build": "^21.1.2",
    "@angular/cli": "^21.1.2",
    "@angular/compiler-cli": "^21.1.0",
    "jsdom": "^27.1.0",
    "typescript": "~5.9.2",
    "vitest": "^4.0.8"
  }
}
```

### frontend/src/main.ts

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { AppComponent } from './app/app';

bootstrapApplication(AppComponent, appConfig)
  .catch((err) => console.error(err));
```

### frontend/src/app/app.routes.ts

```ts
import { Routes } from '@angular/router';
import { StudentDashboardComponent } from './components/student-dashboard/student-dashboard.component';

export const routes: Routes = [
    { path: '', component: StudentDashboardComponent }
];
```

### frontend/src/app/app.config.ts

```ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes), provideHttpClient()]
};
```

### frontend/src/app/app.ts

```ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class AppComponent { }
```

### frontend/src/app/app.html

```html
<router-outlet></router-outlet>
```

### frontend/src/app/services/student.service.ts

```ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface Student {
    _id?: string;
    name: string;
    email: string;
    course: string;
    age: number;
}

@Injectable({
    providedIn: 'root'
})
export class StudentService {
    private apiUrl = 'http://localhost:5000/api/students';

    constructor(private http: HttpClient) { }

    getStudents(): Observable<Student[]> {
        return this.http.get<Student[]>(this.apiUrl);
    }

    createStudent(student: Student): Observable<Student> {
        return this.http.post<Student>(this.apiUrl, student);
    }

    updateStudent(id: string, student: Student): Observable<Student> {
        return this.http.put<Student>(`${this.apiUrl}/${id}`, student);
    }

    deleteStudent(id: string): Observable<{ message: string }> {
        return this.http.delete<{ message: string }>(`${this.apiUrl}/${id}`);
    }
}
```

### frontend/src/app/components/student-dashboard/student-dashboard.component.ts

```ts
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormBuilder, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
import { Student, StudentService } from '../../services/student.service';

@Component({
    selector: 'app-student-dashboard',
    standalone: true,
    imports: [CommonModule, ReactiveFormsModule],
    templateUrl: './student-dashboard.component.html',
    styleUrls: ['./student-dashboard.component.css']
})
export class StudentDashboardComponent implements OnInit {
    students: Student[] = [];
    studentForm: FormGroup;
    editingId: string | null = null;
    loading = false;
    successMessage = '';
    errorMessage = '';

    constructor(
        private fb: FormBuilder,
        private studentService: StudentService
    ) {
        this.studentForm = this.fb.group({
            name: ['', Validators.required],
            email: ['', [Validators.required, Validators.email]],
            course: ['', Validators.required],
            age: [null, [Validators.required, Validators.min(1)]]
        });
    }

    ngOnInit(): void {
        this.fetchStudents();
    }

    fetchStudents(): void {
        this.loading = true;
        this.errorMessage = '';
        this.studentService.getStudents().subscribe({
            next: (data) => {
                this.students = data;
                this.loading = false;
            },
            error: (err) => {
                console.error(err);
                this.errorMessage = err?.error?.message || 'Failed to load students. Please check backend connection.';
                this.loading = false;
            }
        });
    }

    onSubmit(): void {
        if (this.studentForm.invalid) {
            this.errorMessage = 'Please fill all required fields correctly.';
            return;
        }

        this.successMessage = '';
        this.errorMessage = '';

        const payload: Student = this.studentForm.value;

        if (this.editingId) {
            this.studentService.updateStudent(this.editingId, payload).subscribe({
                next: (updatedStudent) => {
                    this.students = this.students.map((student) =>
                        student._id === updatedStudent._id ? updatedStudent : student
                    );
                    this.successMessage = 'Student updated successfully.';
                    this.resetForm();
                },
                error: (err) => {
                    console.error(err);
                    this.errorMessage = err?.error?.message || 'Failed to update student.';
                }
            });
        } else {
            this.studentService.createStudent(payload).subscribe({
                next: (createdStudent) => {
                    this.students = [createdStudent, ...this.students];
                    this.successMessage = 'Student saved successfully.';
                    this.resetForm();
                },
                error: (err) => {
                    console.error(err);
                    this.errorMessage = err?.error?.message || 'Failed to create student.';
                }
            });
        }
    }

    onEdit(student: Student): void {
        this.editingId = student._id || null;
        this.studentForm.patchValue({
            name: student.name,
            email: student.email,
            course: student.course,
            age: student.age
        });
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    onDelete(id?: string): void {
        if (!id) return;
        const ok = confirm('Are you sure you want to delete this student?');
        if (!ok) return;

        this.successMessage = '';
        this.errorMessage = '';

        this.studentService.deleteStudent(id).subscribe({
            next: () => {
                this.students = this.students.filter((student) => student._id !== id);
                this.successMessage = 'Student deleted successfully.';
            },
            error: (err) => {
                console.error(err);
                this.errorMessage = err?.error?.message || 'Failed to delete student.';
            }
        });
    }

    resetForm(): void {
        this.studentForm.reset();
        this.editingId = null;
    }
}
```

### frontend/src/app/components/student-dashboard/student-dashboard.component.html

```html
<div class="container">
    <h2>🎓 Student Dashboard (CRUD)</h2>

    <p class="message success" *ngIf="successMessage">{{ successMessage }}</p>
    <p class="message error" *ngIf="errorMessage">{{ errorMessage }}</p>

    <form [formGroup]="studentForm" (ngSubmit)="onSubmit()" class="form-card">
        <div>
            <label>Name</label>
            <input type="text" formControlName="name" placeholder="Enter name" />
        </div>

        <div>
            <label>Email</label>
            <input type="email" formControlName="email" placeholder="Enter email" />
        </div>

        <div>
            <label>Course</label>
            <input type="text" formControlName="course" placeholder="Enter course" />
        </div>

        <div>
            <label>Age</label>
            <input type="number" formControlName="age" placeholder="Enter age" />
        </div>

        <div class="buttons">
            <button type="submit" [disabled]="studentForm.invalid">
                {{ editingId ? 'Update Student' : 'Create Student' }}
            </button>
            <button type="button" class="secondary" (click)="resetForm()">Clear</button>
        </div>
    </form>

    <div class="table-wrap" *ngIf="!loading; else loadingTpl">
        <table *ngIf="students.length > 0; else emptyTpl">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Email</th>
                    <th>Course</th>
                    <th>Age</th>
                    <th class="actions-col">Actions</th>
                </tr>
            </thead>
            <tbody>
                <tr *ngFor="let s of students">
                    <td>{{ s.name }}</td>
                    <td>{{ s.email }}</td>
                    <td>{{ s.course }}</td>
                    <td>{{ s.age }}</td>
                    <td>
                        <button class="edit" (click)="onEdit(s)">Edit</button>
                        <button class="delete" (click)="onDelete(s._id)">Delete</button>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>

    <ng-template #loadingTpl>
        <p>Loading students...</p>
    </ng-template>

    <ng-template #emptyTpl>
        <p>No student records found.</p>
    </ng-template>
</div>
```

### frontend/src/app/components/student-dashboard/student-dashboard.component.css

```css
.container {
    max-width: 900px;
    margin: 24px auto;
    font-family: Arial, sans-serif;
    padding: 0 12px;
}

h2 {
    margin-bottom: 16px;
}

.message {
    padding: 10px 12px;
    border-radius: 8px;
    margin-bottom: 12px;
    border: 1px solid transparent;
}

.message.success {
    background: #ecfdf3;
    border-color: #86efac;
    color: #166534;
}

.message.error {
    background: #fef2f2;
    border-color: #fca5a5;
    color: #991b1b;
}

.form-card {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    background: #f7f9fc;
    border: 1px solid #e6e9ef;
    border-radius: 10px;
    padding: 16px;
    margin-bottom: 20px;
}

.form-card label {
    display: block;
    margin-bottom: 6px;
    font-size: 13px;
    color: #444;
}

.form-card input {
    width: 100%;
    padding: 9px;
    border: 1px solid #ccd3e0;
    border-radius: 6px;
}

.buttons {
    grid-column: 1 / -1;
    display: flex;
    gap: 10px;
    margin-top: 4px;
}

button {
    border: 0;
    padding: 10px 14px;
    border-radius: 6px;
    cursor: pointer;
    background: #2563eb;
    color: #fff;
}

button.secondary {
    background: #64748b;
}

button.edit {
    background: #0ea5e9;
    margin-right: 8px;
}

button.delete {
    background: #ef4444;
}

button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

.table-wrap {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    background: #fff;
}

th,
td {
    border: 1px solid #e4e7ed;
    padding: 10px;
    text-align: left;
}

th {
    background: #f1f5f9;
}

.actions-col {
    width: 180px;
}
```
