# Project Structure – Earthly

Below is an overview of the Earthly web application's folder structure and key modules.

```
Earthly-WebApp/
│
├── assets/                 # Images, icons, and CSS/JS dependencies
│   ├── css/
│   ├── js/
│   └── images/
│
├── config/                 # Configuration files
│   └── db_connect.php
│
├── includes/               # Common PHP includes (header, footer, etc.)
│
├── modules/                # Core functional modules
│   ├── calculator/         # Carbon footprint calculator
│   ├── dashboard/          # User dashboard and analytics
│   ├── quizzes/            # Eco quizzes and challenges
│   ├── community/          # Forum/blog components
│   └── map/                # Virtual tree planting
│
├── index.php               # Homepage
├── login.php               # User authentication
├── register.php            # Registration form
├── about.php               # Project info page
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── PROJECT_STRUCTURE.md
└── .gitignore
```

---

## ⚙️ Technologies
- **Frontend:** HTML5, CSS3, JavaScript  
- **Libraries:** Leaflet.js, Chart.js, Bootstrap  
- **Backend:** PHP (XAMPP), MySQL  
- **Version Control:** Git & GitHub  

---

## 🧱 Modules Summary
| Module | Description |
|---------|-------------|
| Calculator | Calculates user carbon footprint using lifestyle data |
| Map | Allows tree planting and tracking on a virtual map |
| Dashboard | Displays progress with visual analytics |
| Quiz | Engages users through interactive eco quizzes |
| Community | Forum for sharing eco ideas and posts |
| Admin | Manages users, content, and data |

---

This structure ensures modularity, scalability, and easy maintenance.
