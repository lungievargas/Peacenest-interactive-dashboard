🕊️ PeaceNest – Mortuary Management System

PeaceNest is an integrated Mortuary Management and Funeral Policy Administration System designed to digitize and streamline mortuary operations, funeral policy administration, claims processing and deceased-person record management.

The platform provides a centralized, interactive dashboard that enables management and authorized personnel to monitor mortuary occupancy, track deceased-person admissions and releases, manage active funeral policies, process claims and oversee financial activities.

The goal is to create a secure, efficient and user-friendly ecosystem that improves operational visibility, accountability and service delivery.

🚀 Key Features

 1. Interactive Management Dashboard
- Real-time overview of mortuary operations.
- Active, pending and expired funeral policies.
- Total deceased persons currently in custody.
- Daily admissions and body releases.
- Mortuary storage capacity and occupancy.
- Pending, approved and rejected claims.
- Outstanding premiums and payment summaries.
- Interactive charts and analytics.

 2. Mortuary Management
- Deceased-person registration and identification.
- Unique mortuary reference numbers.
- Admission and discharge management.
- Next-of-kin information.
- Body storage allocation and tracking.
- Preservation records.
- Release authorization and documentation.
- Historical admission and release records.

3. Funeral Policy Management
- Policyholder registration.
- Beneficiary and dependant management.
- Funeral cover categories.
- Policy activation and approval workflows.
- Premium and instalment tracking.
- Policy schedules and document management.
- Policy renewal and expiry monitoring.

### 4. Claims Management
- Funeral claim registration.
- Policy verification and eligibility checks.
- Supporting document uploads.
- Claims assessment and approval.
- Claims rejection and status tracking.
- Claims settlement monitoring.
- Claims history and audit trails.

 5. Payments and Financial Management
- Premium collection tracking.
- Outstanding balance monitoring.
- Payment history.
- Financial summaries.
- Policy payment reconciliation.

6. Reports and Analytics
- Mortuary occupancy reports.
- Admissions and releases reports.
- Funeral policy reports.
- Claims processing reports.
- Premium collection reports.
- Financial performance analytics.

 7. User Management and Security
- Secure authentication.
- Role-based access control.
- User permissions.
- Activity logs and audit trails.
- Protected access to sensitive records.

---

🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Frontend Language | JavaScript |
| Backend | Python / Django |
| API | Django REST Framework |
| Database | PostgreSQL |
| Authentication | Django Authentication / JWT |
| UI Styling | Tailwind CSS |
| Charts | Recharts |
| Version Control | Git / GitHub |

 🏗️ System Architecture

PeaceNest will follow a decoupled client-server architecture.

```text
                 PEACENEST SYSTEM
                       |
          +------------+------------+
          |                         |
     FRONTEND                   BACKEND
      React.js                   Django
          |                         |
     Dashboard UI              Django REST API
     Policy Management         Business Logic
     Mortuary Records           Authentication
     Claims Interface           Permissions
          |                         |
          +---------- API ----------+
                       |
                   PostgreSQL
                   Database
```

The React frontend communicates with the Django backend through RESTful APIs. Django handles business logic, authentication, validation and database operations, while PostgreSQL stores application data.

📁 Proposed Project Structure

```text
PeaceNest/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   ├── Dashboard/
│   │   │   ├── Mortuary/
│   │   │   ├── Policies/
│   │   │   ├── Claims/
│   │   │   ├── Payments/
│   │   │   └── Reports/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── accounts/
│   ├── mortuary/
│   ├── policies/
│   ├── claims/
│   ├── payments/
│   ├── reports/
│   ├── manage.py
│   └── requirements.txt
│
├── docs/
│
├── .gitignore
└── README.md
```
 ⚙️ Installation and Setup

 Prerequisites

Ensure the following are installed:

- Python 3.11+
- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/PeaceNest.git

cd PeaceNest
```

### 2. Backend Setup – Django

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install django djangorestframework
pip install django-cors-headers
pip install psycopg[binary]
pip install djangorestframework-simplejwt
```

Create the Django project and applications as needed.

Run database migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Create an administrator account:

```bash
python manage.py createsuperuser
```

Start the development server:

```bash
python manage.py runserver
```

Backend development server:

`http://127.0.0.1:8000/`

### 3. Frontend Setup – React

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Install recommended libraries:

```bash
npm install axios react-router-dom recharts lucide-react
```

Start the React development server:

```bash
npm run dev
```

Frontend development server:

`http://localhost:5173/`

---

 🔐 Security Considerations

PeaceNest will handle sensitive personal and mortuary records. Security will therefore be a core development priority.

Planned security measures:

- Role-based access control.
- Secure password storage.
- JWT-based API authentication.
- API permission enforcement.
- Input validation and sanitization.
- Secure document storage.
- Audit logging.
- Database backup and recovery.
- Protection of personally identifiable information.

## 🗺️ Development Roadmap

- [ ] Project initialization and environment configuration.
- [ ] Database design and Django backend setup.
- [ ] User authentication and role management.
- [ ] React frontend and dashboard development.
- [ ] Mortuary admission and release management.
- [ ] Funeral policy administration.
- [ ] Claims processing and approval workflows.
- [ ] Payments and financial management.
- [ ] Interactive reporting and analytics.
- [ ] Notifications and automated reminders.
- [ ] Security testing and quality assurance.
- [ ] Deployment and production configuration.

🎯 Project Vision

To develop a centralized, intelligent and secure mortuary management ecosystem that simplifies funeral administration, improves operational efficiency and provides management with accurate, accessible and actionable information.

PeaceNest – Bringing dignity, accountability and efficiency to mortuary management.

👨‍💻 Development

This project is under active development.

Repository: PeaceNest-interactive-dashboard  
Frontend: React.js  
Backend: Django REST Framework  
Database: PostgreSQL/Firebase

