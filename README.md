# 🚀 MANAMASI VEERA RAGHAVULU — Personal Portfolio

A modern, responsive, full-stack personal portfolio website built using **HTML, CSS, JavaScript, Node.js, Express.js and MongoDB**.

The portfolio showcases my education, technical skills, certifications, projects, achievements and contact information.

## 🌟 Features

- Modern dark futuristic UI (Blue & Black theme)
- Fully responsive design
- Personal introduction and career objective
- Education details
- Technical skills showcase
- Certifications and achievements
- Dynamic projects loaded from MongoDB
- Working contact form
- Contact messages stored in MongoDB
- Express.js REST API
- Mobile-friendly navigation

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | REST API and server |
| MongoDB | Database |
| Mongoose | Database integration |
| Git & GitHub | Version control |

## 📁 Project Structure

```text
MANAMASI-PERSONAL-PORTFOLIO/
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── server.js
├── package.json
├── package-lock.json
├── .env.example
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Install Requirements

Install the following:

- Node.js: https://nodejs.org/
- Visual Studio Code: https://code.visualstudio.com/
- MongoDB Atlas: https://www.mongodb.com/atlas
- Git: https://git-scm.com/

### Step 2: Clone Repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/personal-portfolio.git
```

### Step 3: Open Project

```bash
cd personal-portfolio
```

### Step 4: Install Dependencies

```bash
npm install
```

### Step 5: Configure MongoDB

1. Create a MongoDB Atlas account.
2. Create a free database cluster.
3. Copy your MongoDB connection string.
4. Create a `.env` file in the project root.
5. Add your database connection:

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
```

**Important:** Never upload your `.env` file or database password to GitHub.

### Step 6: Run the Project

```bash
npm start
```

Open your browser:

```text
http://localhost:3000
```

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check server and database status |
| GET | `/api/projects` | Retrieve portfolio projects |
| POST | `/api/messages` | Submit contact form messages |

### Contact API Example

```json
{
  "name": "Your Name",
  "email": "yourmail@gmail.com",
  "subject": "Portfolio Enquiry",
  "message": "Hello, I would like to connect."
}
```

## 👩‍💻 Personal Details

**Name:** MANAMASI VEERA RAGHAVULU

**Branch:** B.Tech – Computer Science and Engineering (Artificial Intelligence)

**College:** Sri Venkatesa Perumal College of Engineering & Technology

**Email:** lokeshyadavmanamasi@gmail.com

**Location:** Tirupati, Andhra Pradesh, India

## 🎯 Project Objective

The main objective of this project is to develop a professional personal portfolio website that presents my academic background, technical abilities, certifications and project experience.

It also demonstrates full-stack web development concepts through backend APIs and MongoDB database integration.

## 🚀 Future Enhancements

- Admin dashboard for managing projects
- Resume download functionality
- Email notifications
- Dark/light theme switch
- Advanced animations
- Improved security and spam protection

## 👨‍💻 Developer

**MANAMASI VEERA RAGHAVULU**

B.Tech – CSE (Artificial Intelligence)

---

⭐ If you like this project, consider giving the repository a star on GitHub.

**Thank you for visiting my portfolio!**

