# IPL Dashboard App 🏏

A React.js application to display IPL teams, team-wise match data, and match statistics, built as part of NxtWave's CCBP Intensive Program.

**🔗 Live Demo**: [https://MariIplDash.ccbp.tech](https://MariIplDash.ccbp.tech)

---

## 🔥 Features

- Lists all IPL teams fetched from the API.
- Navigates to team-specific match details using React Router.
- Displays:
  - Team banner
  - Latest match summary
  - Recent matches
- Responsive design for all screen sizes.
- Loader spinner shown during data fetching.

---

## 🚀 Tech Stack

- **React JS**
- **React Router**
- **CSS3**
- **JavaScript (ES6+)**
- **ESLint & Husky (Pre-commit hooks)**
- **react-loader-spinner**

---

## 📂 Folder Structure

iplDashboardApp/
├── public/
├── src/
│ ├── components/
│ │ ├── Home/
│ │ ├── TeamCard/
│ │ ├── TeamMatches/
│ │ ├── LatestMatch/
│ │ ├── MatchCard/
│ │ └── NotFound/
│ ├── App.js
│ ├── index.js
│ └── setupTests.js
├── .eslintrc.json
├── package.json
└── README.md



---

## 📌 Key Implementation Details

### Home Page (`/`)
- API: `https://apis.ccbp.in/ipl`
- Displays all team cards using `TeamCard` component.
- Shows a loader while data is being fetched.
- Clicking a team navigates to `/team-matches/:id`.

### Team Matches Page (`/team-matches/:id`)
- API: `https://apis.ccbp.in/ipl/:id`
- Shows:
  - Team banner (`alt="team banner"`)
  - Latest match (`LatestMatch` component)
  - Recent matches (`MatchCard` components)
- Applies a background color dynamically based on the team.

---

## 🧪 Test & ESLint Rules

This project uses **ESLint** and **Husky** for strict code checks before every commit.

### Common Test Requirements:
- Use `data-testid="loader"` inside a wrapper div for the loader component.
- `alt` for team banner image must be `"team banner"`.
- Convert all API response keys from snake_case to camelCase.
- Use proper tag types and semantic HTML.

> 🛑 If you see `husky > pre-commit hook failed`, it means your code has lint errors.  
> ✅ Fix the errors or temporarily use `--no-verify` if you’ve handled them already.

---

## 🖼️ Screenshots

### Home Page
![Home Page](https://assets.ccbp.in/frontend/content/react-js/ipl-dashboard-home-lg-output.png)

### Team Matches Page
![Team Matches](https://assets.ccbp.in/frontend/content/react-js/ipl-dashboard-team-matches-lg-output-v2.png)

---

## 📦 Installation & Setup

```bash
# Clone the repo
git clone https://github.com/your-username/ipl-dashboard-app.git

# Navigate to the project directory
cd ipl-dashboard-app

# Install all dependencies
npm install

# Start the development server
npm start

## 🔗 APIs Used
✅ Teams List
Endpoint: https://apis.ccbp.in/ipl

Method: GET

✅ Team Matches
Endpoint: https://apis.ccbp.in/ipl/:id

Example: https://apis.ccbp.in/ipl/KKR

Method: GET

🧠 Concepts Practiced
React class components

Lifecycle methods: componentDidMount

State management and async setState

Fetching and formatting API data

Conditional rendering

React Router: Route, Link, withRouter

Responsive layouts using CSS

ESLint and Husky for code quality

✍️ Author
Name: Maridi99-coder

Project ID: RJSCP9EFN6

Platform: NxtWave CCBP Intensive

## 📜 License

```text
This project is a part of the NxtWave CCBP Intensive program and is intended for educational purposes only.

You are not permitted to use this code for commercial purposes or redistribute it as your own.

All rights to the design, logic, and code are reserved by the original author and NxtWave.

© 2025 Maridi99-coder. All rights reserved.






