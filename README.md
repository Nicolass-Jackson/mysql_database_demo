# Join Us - Email Waitlist Application

A simple and elegant email waitlist collection web application built with Node.js, Express, and MySQL.

## Overview

Join Us is a lightweight web application designed to capture email signups and build a waitlist. Users can enter their email addresses on the homepage, and the application stores them in a MySQL database while displaying a real-time count of all registered users.

## Features

- ✨ Modern, responsive UI with a clean design
- 📧 Email collection and storage in MySQL
- 👥 Real-time user count display
- 🎨 Smooth animations and hover effects
- 📱 Mobile-friendly interface
- ⚡ Fast and lightweight

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MySQL
- **Templating**: EJS
- **Frontend**: HTML5, CSS3, JavaScript
- **Utilities**: Body-parser, Faker (for development data generation)

## Prerequisites

Before you begin, ensure you have:
- Node.js (v14 or higher)
- MySQL Server running locally
- npm (comes with Node.js)

## Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd JoinUs
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create MySQL database**
   ```sql
   CREATE DATABASE join_us;
   
   USE join_us;
   
   CREATE TABLE users (
     id INT AUTO_INCREMENT PRIMARY KEY,
     email VARCHAR(255) UNIQUE NOT NULL,
     created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

4. **Configure database connection**
   - Open `app.js`
   - Update the MySQL connection details if needed:
     ```javascript
     var connection = mysql.createConnection({
         host: 'localhost',
         user: 'root',
         password: 'your_password',
         database: 'join_us'
     });
     ```

## Usage

1. **Start the server**
   ```bash
   node app.js
   ```

2. **Open in browser**
   - Navigate to `http://localhost:8080`

3. **Submit emails**
   - Enter an email address and click "Join Now"
   - The page will refresh and display the updated user count

## Project Structure

```
JoinUs/
├── app.js                 # Main Express server
├── package.json          # Project dependencies
├── public/
│   └── app.css          # Styling
└── views/
    └── home.ejs         # Homepage template
```

## API Routes

- **GET** `/` - Display homepage with user count
- **POST** `/register` - Register a new email
- **GET** `/joke` - Test route (returns a joke)
- **GET** `/random_num` - Test route (returns a number)

## Styling

The application features a modern, centered design with:
- Full-height viewport layout
- Custom background image
- Responsive input fields and buttons
- Smooth hover transitions
- Mobile-friendly padding and sizing

## Development

To generate test data with Faker:
- Edit `app.js` and uncomment the data generation section
- Run the script to insert sample data into the database

## Future Enhancements

- Email validation
- Duplicate email prevention
- Admin dashboard for viewing signups
- Email notifications
- Export user data to CSV
- User count chart/analytics

## License

ISC

## Author

Your Name

---

**Note**: This project is designed for learning and development purposes. For production use, ensure proper security measures are in place (password hashing, input sanitization, HTTPS, etc.)
