🛠 Features

View all equipment in a table

Add new equipment with validation

Edit existing equipment

Delete equipment

Equipment attributes:

Name (text)

Type (dropdown: Machine, Vessel, Tank, Mixer)

Status (dropdown: Active, Inactive, Under Maintenance)

Last Cleaned Date (date picker)

Optional enhancements (if implemented):

Search/filter functionality

Sorting on table columns

Mobile-responsive design

💻 Tech Stack

Frontend: React (Create React App)

Backend: Node.js + Express

Database: JSON file (can be replaced with MongoDB, PostgreSQL, or SQLite)

Others: Axios for API calls, basic CSS for styling

⚙ Installation & Setup

Clone the repository:

git clone https://github.com/iamkeerthid/equipment-tracker.git
cd equipment-tracker


Install backend dependencies:

cd backend
npm install


Start the backend server:

npm start


Server runs at http://localhost:5000

Install frontend dependencies:

cd ../frontend
npm install


Start the frontend server:

npm start


Frontend runs at http://localhost:3000

Ensure backend is running before using the app

📝 Assumptions Made

No authentication/login is required

JSON file is used as a database for simplicity

Equipment types and statuses are fixed dropdown options

Users are expected to input valid data (basic validation added)


📂 Project Structure
equipment-tracker/
├── backend/           # Node.js + Express backend
│   ├── routes/        # API routes
│   ├── data.json      # Sample data storage
│   └── server.js
├── frontend/          # React frontend
│   ├── src/
│   │   ├── components/
│   │   ├── App.js
│   │   └── index.js
└── README.md

📌 How to Use

Open the frontend in the browser (http://localhost:3000)

View all equipment in the table

Add new equipment using the form

Edit existing equipment by clicking the Edit button

Delete equipment by clicking the Delete button

📎 Repository Link

https://github.com/iamkeerthid/equipment-tracker