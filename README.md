# Contact Keeper Server 🗂️

A robust Node.js backend API for managing and organizing contacts efficiently. Built with Express.js and MongoDB, this server provides secure CRUD operations with JWT-based authentication, enabling seamless contact management for modern applications.

## 🌟 Key Features

- **Secure Authentication** - JWT token-based user authentication and authorization
- **Full CRUD Operations** - Create, Read, Update, and Delete contacts with ease
- **User-Specific Data** - Each user can manage their own contacts securely
- **RESTful API Design** - Clean, standard REST endpoints for integration
- **MongoDB Integration** - Persistent data storage with MongoDB
- **Error Handling** - Comprehensive error management and validation
- **Scalable Architecture** - Built to handle growing data needs

## 🛠️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)
- **Validation**: Express validator middleware
- **Architecture**: RESTful API

## 📦 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas cloud)
- Git

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/meenbajwa/contact-keeper-server.git
   cd contact-keeper-server
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory:
   ```
   PORT=5000
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/contact-keeper
   JWT_SECRET=your_secret_key_here
   NODE_ENV=development
   ```

4. **Start the server**
   ```bash
   npm start
   # or for development with auto-reload
   npm run dev
   ```

The server will run on `http://localhost:5000`

## 🚀 API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and receive JWT token

### Contacts
- `GET /api/contacts` - Get all contacts for logged-in user
- `GET /api/contacts/:id` - Get a specific contact
- `POST /api/contacts` - Create a new contact
- `PUT /api/contacts/:id` - Update a contact
- `DELETE /api/contacts/:id` - Delete a contact

## 📋 Project Structure

```
contact-keeper-server/
├── config/           # Database and configuration files
├── middleware/       # Authentication and validation middleware
├── models/           # MongoDB schemas for User and Contact
├── routes/           # API endpoint definitions
├── server.js         # Main server entry point
└── package.json      # Dependencies and scripts
```

## 💡 Usage Example

### Register a User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com","password":"pass123"}'
```

### Create a Contact
```bash
curl -X POST http://localhost:5000/api/contacts \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com","phone":"9876543210"}'
```

## 🔒 Security Features

- JWT authentication for secure API access
- Password encryption before storage
- Protected routes requiring valid tokens
- Input validation to prevent injection attacks
- CORS configuration for controlled access

## 🚧 Future Enhancements

- Contact groups/categories
- Contact sharing between users
- Contact backup and export functionality
- Email notifications
- Advanced search and filtering
- Rate limiting for API protection

## 👨‍💻 Author

**Jasmeen Kaur**
- GitHub: [@meenbajwa](https://github.com/meenbajwa)
- LinkedIn: [Jasmeen Kaur](https://www.linkedin.com/in/jasmeen-kaur-bb8b86409/)

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to open issues and submit pull requests to improve this project.

---

**Built with ❤️ for efficient contact management**
