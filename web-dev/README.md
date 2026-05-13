# CIS 4004 – Web-Based Information Technology
**University of Central Florida | Summer 2025 | 3 Credits**

> Full-stack web development: HTML5/CSS3, Bootstrap, JavaScript (33 topics), jQuery, Git, Node.js/Express backend, SQL, and React. Four hands-on assignments covering the entire modern web stack.

---

## 📋 Course Overview

CIS 4004 is the most comprehensive web development course in the UCF IT program. Students build progressively complex applications over 13 weeks, culminating in React single-page applications backed by a Node.js/Express API. The JavaScript section alone covers 33 separate topic slide decks.

---

## 🗂 Weekly Curriculum

| Week | Topic |
|------|-------|
| 1 | Introduction to Web Technologies, HTTP, DNS, browsers |
| 2 | HTML5 — structure, semantic elements, forms, metadata |
| 3 | CSS3 — box model, selectors, Flexbox |
| 4 | Bootstrap 5 — grid, components, utilities |
| 5 | JavaScript — syntax, variables, operators, types |
| 6 | JavaScript — functions, events, DOM manipulation |
| 7 | JavaScript — cookies, animations, form validation, RegExp |
| 8 | jQuery; Git & version control |
| 9 | Node.js + Express — HTTP servers, routing |
| 10 | Backend — SQL integration, persistence, microservices |
| 11 | React — JSX, components, props |
| 12 | React — state, events, hooks |
| 13 | Final grades |

---

## 💻 Assignments

### Assignment 1 – HTML, CSS & Bootstrap Portfolio | Score: (completed)
**Description:** Built a multi-page personal/professional portfolio website using semantic HTML5, custom CSS3, and Bootstrap 5 responsive components.

**Pages built:**
- `index.html` — Landing page with hero section, Bootstrap navbar, responsive grid
- `about.html` — Bio with Bootstrap card components, skills progress bars
- `projects.html` — Project showcase with Bootstrap cards, modals for detail views
- `contact.html` — Contact form with Bootstrap validation states

**Technical features:**
```html
<!-- Semantic HTML5 structure -->
<header>
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container-fluid">
      <a class="navbar-brand" href="#">Ocean Uddin</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="projects.html">Projects</a></li>
        </ul>
      </div>
    </div>
  </nav>
</header>

<main>
  <section class="hero bg-primary text-white py-5">
    <div class="container">
      <div class="row align-items-center">
        <div class="col-md-8">
          <h1 class="display-4">Ocean Uddin</h1>
          <p class="lead">UCF IT Student | Cybersecurity Enthusiast</p>
        </div>
      </div>
    </div>
  </section>
</main>
```

**CSS custom styles:**
```css
:root {
  --primary-color: #1a1a2e;
  --accent-color: #0f3460;
  --highlight: #e94560;
}

.hero { background: linear-gradient(135deg, var(--primary-color), var(--accent-color)); }
.skill-bar { width: 0; animation: fillBar 1.5s ease forwards; }
@keyframes fillBar { to { width: var(--target-width); } }
```

---

### Assignment 2 – Server Upload & Configuration
**Description:** Deployed web project to UCF's student web server using FTP/SCP. Configured .htaccess for URL rewriting. Verified proper MIME types and file permissions.

---

### Assignment 3 – JavaScript Interactive Application | Score: (completed)
**Description:** Built a feature-rich single-page application using vanilla JavaScript (no frameworks). Created a task manager / to-do list application.

**Features implemented:**
```javascript
// Task Manager Application
class TaskManager {
    constructor() {
        this.tasks = JSON.parse(localStorage.getItem('tasks')) || [];
        this.render();
    }

    addTask(text, priority, dueDate) {
        const task = {
            id: Date.now(),
            text,
            priority,
            dueDate,
            completed: false,
            createdAt: new Date().toISOString()
        };
        this.tasks.push(task);
        this.save();
        this.render();
    }

    deleteTask(id) {
        this.tasks = this.tasks.filter(t => t.id !== id);
        this.save();
        this.render();
    }

    toggleComplete(id) {
        const task = this.tasks.find(t => t.id === id);
        if (task) { task.completed = !task.completed; this.save(); this.render(); }
    }

    filterByPriority(priority) {
        return priority === 'all'
            ? this.tasks
            : this.tasks.filter(t => t.priority === priority);
    }

    render() {
        const container = document.getElementById('task-list');
        container.innerHTML = '';
        this.filterByPriority(this.currentFilter).forEach(task => {
            const el = document.createElement('div');
            el.className = `task-item ${task.priority} ${task.completed ? 'done' : ''}`;
            el.innerHTML = `
                <span onclick="manager.toggleComplete(${task.id})">${task.text}</span>
                <span class="badge ${task.priority}">${task.priority}</span>
                <span class="due">${task.dueDate}</span>
                <button onclick="manager.deleteTask(${task.id})">×</button>
            `;
            container.appendChild(el);
        });
        this.save();
    }

    save() { localStorage.setItem('tasks', JSON.stringify(this.tasks)); }
}

// Form validation with RegExp
function validateEmail(email) {
    return /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/.test(email);
}

// Cookie helpers
function setCookie(name, value, days) {
    const expires = new Date(Date.now() + days * 864e5).toUTCString();
    document.cookie = `${name}=${encodeURIComponent(value)}; expires=${expires}; path=/`;
}
```

---

### Assignment 5 – React Single-Page Application | Score: (completed)
**Description:** Built a React SPA — a course grade calculator and GPA tracker.

**Architecture:**
```
src/
├── App.jsx                  (root component, routing)
├── components/
│   ├── CourseCard.jsx        (individual course display)
│   ├── GradeForm.jsx         (add/edit course grades)
│   ├── GPADisplay.jsx        (animated GPA gauge)
│   └── SemesterSelector.jsx  (filter by semester)
├── hooks/
│   └── useLocalStorage.js    (custom hook for persistence)
└── utils/
    └── gpaCalculator.js      (GPA calculation logic)
```

**Key React code:**
```jsx
import { useState, useEffect, useCallback } from 'react';

function GradeCalculator() {
    const [courses, setCourses] = useLocalStorage('courses', []);
    const [filter, setFilter] = useState('all');

    const gpa = useMemo(() => {
        const filtered = filter === 'all' ? courses : courses.filter(c => c.semester === filter);
        if (filtered.length === 0) return 0;
        const totalPoints = filtered.reduce((sum, c) => sum + (c.gradePoints * c.credits), 0);
        const totalCredits = filtered.reduce((sum, c) => sum + c.credits, 0);
        return totalCredits > 0 ? (totalPoints / totalCredits).toFixed(2) : 0;
    }, [courses, filter]);

    const addCourse = useCallback((course) => {
        setCourses(prev => [...prev, { ...course, id: Date.now() }]);
    }, [setCourses]);

    return (
        <div className="calculator">
            <GPADisplay gpa={gpa} />
            <SemesterSelector onChange={setFilter} />
            <div className="course-list">
                {courses.map(c => <CourseCard key={c.id} course={c} onDelete={deleteCourse} />)}
            </div>
            <GradeForm onSubmit={addCourse} />
        </div>
    );
}
```

---

## 🔐 Security Relevance — Web Attack Surface

Every technology in this course has corresponding attack vectors:

| Technology | Attack Vectors |
|-----------|---------------|
| HTML | HTML injection, clickjacking |
| CSS | CSS exfiltration attacks |
| JavaScript | XSS (stored/reflected/DOM), prototype pollution |
| jQuery | DOM-based XSS via `html()`, `append()` |
| Cookies | Session hijacking, CSRF |
| RegExp | ReDoS (catastrophic backtracking) |
| Node.js/Express | Server-side JS injection, path traversal |
| SQL (via backend) | SQL injection |
| React | dangerouslySetInnerHTML XSS |

---

## 🎯 Career Relevance
Full-stack web knowledge is essential for: web application penetration testing (OWASP Top 10 attacks require understanding the full web stack), application security engineering (secure code review), and DevOps roles. This course directly maps to **PortSwigger BSCP**, **eWPT**, and front-end developer positions.

---

*UCF Information Technology Program | Summer 2025*
