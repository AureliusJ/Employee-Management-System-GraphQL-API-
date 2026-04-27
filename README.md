# Employee Management System

A full-stack Employee Management System built with a **GraphQL API backend** and an **Angular frontend**. Users can register, log in, and perform full CRUD operations on employee records — all secured with JWT authentication.

---

## Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| Node.js + Express | HTTP server |
| Apollo Server | GraphQL layer |
| MongoDB + Mongoose | Database & ODM |
| JWT (jsonwebtoken) | Authentication |
| bcryptjs | Password hashing |

### Frontend
| Technology | Purpose |
|---|---|
| Angular 19 | SPA framework |
| Apollo Angular | GraphQL client |
| Angular Material | UI components |
| Bootstrap 5 | Styling |

---

## Features

- **User Authentication** — Register and log in with JWT-secured sessions
- **Employee List** — View all employees in a searchable table
- **Add Employee** — Create new employee records with photo support
- **View Employee** — Inspect full details of a single employee
- **Update Employee** — Edit employee designation, salary, department, and more
- **Delete Employee** — Remove employees with confirmation
- **Search** — Filter employees by department or designation
- **Route Guards** — All employee pages are protected; unauthenticated users are redirected to login

---

## Project Structure

```
├── Backend/
│   ├── config/
│   │   └── db.js              # MongoDB connection
│   ├── graphql/
│   │   ├── schema.js          # GraphQL type definitions
│   │   └── resolvers.js       # Query & mutation logic
│   ├── middleware/
│   │   └── auth.js            # JWT verification middleware
│   ├── models/
│   │   ├── Employee.js        # Employee Mongoose schema
│   │   └── User.js            # User Mongoose schema
│   └── server.js              # Express + Apollo server entry point
│
└── Frontend/
    └── src/app/
        ├── auth/              # Login & signup components + AuthService
        ├── employees/         # Employee list, add, view, update components
        ├── graphql/           # Apollo client configuration
        └── shared/            # Auth guard + header component
```

---

## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [Angular CLI](https://angular.io/cli) v19
- [MongoDB](https://www.mongodb.com/) (local or Atlas)

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/employee-management-system.git
cd employee-management-system
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file in the `Backend/` directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=4000
```

Start the backend server:

```bash
node server.js
```

The GraphQL API will be available at: `http://localhost:4000/graphql`

### 3. Frontend Setup

```bash
cd Frontend
npm install
ng serve
```

The Angular app will be available at: `http://localhost:4200`

---

## GraphQL API Reference

### Queries

| Query | Arguments | Description | Auth Required |
|---|---|---|---|
| `login` | `username`, `email`, `password!` | Returns a JWT token | No |
| `getAllEmployees` | — | Returns all employee records | Yes |
| `searchEmployeeById` | `eid: ID!` | Returns a single employee | Yes |
| `searchEmployeeByDesignationOrDepartment` | `designation`, `department` | Returns matching employees | Yes |

### Mutations

| Mutation | Arguments | Description | Auth Required |
|---|---|---|---|
| `signup` | `username!`, `email!`, `password!` | Creates a new user account | No |
| `addEmployee` | `first_name!`, `last_name!`, `email!`, `gender!`, `designation!`, `salary!`, `date_of_joining!`, `department!`, `employee_photo` | Adds a new employee | Yes |
| `updateEmployeeById` | `eid!`, `first_name`, `last_name`, `designation`, `salary`, `department` | Updates an employee record | Yes |
| `deleteEmployeeById` | `eid: ID!` | Deletes an employee | Yes |

> All protected operations require an `Authorization: Bearer <token>` header.

---

## Data Models

### User

| Field | Type | Notes |
|---|---|---|
| `username` | String | Unique, required |
| `email` | String | Unique, required |
| `password` | String | Hashed with bcrypt |
| `created_at` | Date | Auto-set |
| `updated_at` | Date | Auto-set |

### Employee

| Field | Type | Notes |
|---|---|---|
| `first_name` | String | Required |
| `last_name` | String | Required |
| `email` | String | Unique, required |
| `gender` | String | `Male`, `Female`, or `Other` |
| `designation` | String | Required |
| `salary` | Number | Min: 1000 |
| `date_of_joining` | Date | Required |
| `department` | String | Required |
| `employee_photo` | String | Optional URL/base64 |

---

## Application Routes (Frontend)

| Route | Component | Protected |
|---|---|---|
| `/login` | LoginComponent | No |
| `/signup` | SignupComponent | No |
| `/employees` | EmployeeListComponent | Yes |
| `/employees/add` | AddEmployeeComponent | Yes |
| `/employees/:id` | ViewEmployeeComponent | Yes |
| `/employees/:id/update` | UpdateEmployeeComponent | Yes |

---

## Screenshots

![main](image.png)
![employee view](image-1.png)


---

## License

This project is for educational purposes (COMP3133 — Full Stack Development II).
