# AI-Powered PC Builder

[Open PC Builder](https://ai-powered-pc-builder.vercel.app/) · [Compare benchmarks](https://ai-powered-pc-builder.vercel.app/benchmarks) · [See a sample build](screenshots/11.PNG)

**What would you put in a gaming PC for ₹80,000?** Set your budget, workload and display resolution to get a suggested parts list with estimated prices in rupees. Compare components, watch reviews and export the build as a PDF. Check current prices and compatibility before buying.

![D3.js chart comparing single-core CPU benchmarks](screenshots/4.PNG)

## How a build comes together

1. The [Express controller](BackEnd/controllers/generateBuild.js) sends your requirements to OpenRouter and parses a structured list of parts and selection reasons.
2. The [benchmark view](FrontEnd/src/components/Benchmarks.jsx) lets you compare selected components with D3.js charts.
3. The [results page](FrontEnd/src/components/BuildResult.jsx) shows component reviews when available and exports a PDF with jsPDF. Signed-in users can save their builds.

## 🚀 Features

- **AI-Generated PC Builds**: Get customized PC configurations based on your needs and budget
- **Component Benchmarks**: Interactive visualizations for comparing PC component performance
- **User Authentication**: Secure login/registration system with JWT authentication
- **Save & Manage Builds**: Save generated builds to your profile for future reference
- **Admin Dashboard**: Admin panel for managing users and system data
- **Responsive Design**: Dark/light mode theme with responsive UI for all devices

## 💻 Tech Stack

### Backend
- **Node.js** with **Express** framework
- **MongoDB** for database with **Mongoose** ODM
- **JWT** for authentication
- **OpenRouter** for build suggestions and the **YouTube Data API** for component reviews
- **Zod** for schema validation

### Frontend
- **React 19** with **Vite** for fast development
- **React Router** for navigation
- **Tailwind CSS** for styling
- **D3.js** for data visualization
- **Axios** for API requests
- **Context API** for state management

## 📝 Project Structure

```
├── BackEnd/
│   ├── config/           # Database connection and configuration
│   ├── controllers/      # Request handlers
│   ├── middleware/       # Auth middleware and request processing
│   ├── models/           # Database schemas
│   ├── routes/           # API routes
│   ├── utils/            # Utility functions and helpers
│   ├── validation/       # Input validation schemas
│   └── server.js         # Entry point
│
└── FrontEnd/
    ├── public/           # Static assets
    └── src/
        ├── assets/       # Images and resources
        ├── components/   # React components
        ├── context/      # Context providers
        ├── services/     # API service functions
        ├── styles/       # CSS files
        └── App.jsx       # Main application component
```

## 🛠️ Installation and Setup

### Prerequisites
- Node.js (v18 or later)
- MongoDB
- npm or yarn

### Backend Setup

1. Clone the repository and enter the backend directory.
   ```bash
   git clone https://github.com/Sumit4689/AI-Powered-PC-Builder.git
   cd AI-Powered-PC-Builder/BackEnd
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the BackEnd directory with the following variables:
   ```
   PORT=11822
   CONNECTION_STRING=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   OPENROUTER_API_KEY=your_openrouter_key
   YOUTUBE_API_KEY=your_youtube_data_api_key
   NODE_ENV=development
   ```

   **Important Note about Environment Variables:**
   - The `.env` file contains sensitive information and is excluded from version control via `.gitignore`
   - Each developer must create their own `.env` file locally
   - For production deployment, set these environment variables on your hosting platform
   - Generate a strong random string for `JWT_SECRET` (recommended 32+ characters)
   - Get a MongoDB connection string from your MongoDB Atlas account or local MongoDB installation
   - Use an OpenRouter key for build generation and a YouTube Data API key for video reviews

4. Start the development server:
   ```bash
   npm run dev
   ```

### Frontend Setup
1. In a second terminal, start at the repository root and enter the frontend directory.
   ```bash
   cd FrontEnd
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the FrontEnd directory with the following variables:
   ```
   VITE_API_URL=http://localhost:11822
   VITE_ENV=development
   ```

   **Note:** Any environment variables for the Vite frontend must be prefixed with `VITE_` to be accessible in the application.

4. Start the development server:
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to `http://localhost:5173`

## Security and Environment Configuration

This project follows security best practices for managing sensitive information:

### Environment Variables
- **Never commit `.env` files to the repository**
- All sensitive credentials are stored in environment variables
- The `.gitignore` file is configured to exclude sensitive files and directories

### Setting Up Environment Variables
1. **Backend (.env file in BackEnd/ directory)**
   ```
   PORT=11822                              # Port for the server to run on
   CONNECTION_STRING=mongodb://...               # Your MongoDB connection string
   JWT_SECRET=your_very_strong_secret_key  # Secret for signing JWT tokens
   OPENROUTER_API_KEY=your_openrouter_key  # Build generation
   YOUTUBE_API_KEY=your_youtube_data_key   # Component reviews
   NODE_ENV=development                    # Environment (development/production)
   ```

2. **Frontend (.env file in FrontEnd/ directory)**
   ```
   VITE_API_URL=http://localhost:11822     # Backend API URL
   VITE_ENV=development                    # Environment (development/production)
   ```

### Secret Generation
For generating secure random strings for JWT_SECRET:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

## Key Features Explained

### AI-Powered Build Generation
The API requests a JSON response from OpenRouter with a component list, prices, compatibility notes and an explanation of each choice. Prices are estimates.

### Benchmark Visualization
The application provides interactive visualizations for component benchmarks, including:
- Bar charts for direct performance comparisons
- Line charts for historical performance trends
- Scatter plots for price-to-performance analysis

### User Authentication System
Secure authentication system with:
- JWT-based authentication
- Password hashing with bcrypt
- Role-based access control (user/admin)
- Protected routes for authenticated users

## API endpoints

All routes use the `/api` prefix defined in [server.js](BackEnd/server.js).

| Area | Routes relative to `/api` |
| --- | --- |
| Sign-in | `POST /register`, `POST /login` |
| Build suggestions | `POST /generateBuild` |
| Saved builds | `POST /builds/save`, `GET /builds/user`, `GET /builds/:id`, `DELETE /builds/:id` |
| Benchmarks | `GET /benchmarks`, `GET /benchmarks/:id`, `POST /benchmarks/compare` |
| Component filters | `GET /benchmarks/types/all`, `GET /benchmarks/brands/:componentType` |
| Account | `PUT /users/update`, `DELETE /users/delete` |
| Administration | `GET /admin/users`, `GET /admin/builds`, `DELETE /admin/users/:id`, `DELETE /admin/builds/:id` |

## Screenshots

<details>
<summary>View the full walkthrough</summary>

### SignUp Page
![SignUp Page](./screenshots/10.PNG)

### Login Page
![Login Page](./screenshots/9.PNG)

### Landing Page
![Landing Page](./screenshots/1.PNG)
![Landing Page Additional](./screenshots/2.PNG)

### About Page
![About Page](./screenshots/3.PNG)

### BenchMarks Page
![BenchMarks Page Additional](./screenshots/5.PNG)
![BenchMarks Page Features](./screenshots/6.PNG)

### Saved Build Page
![Saved Build](./screenshots/7.PNG)

### User Page
![User Page](./screenshots/8.PNG)

### Build Result Page
![Build Result Page](./screenshots/11.PNG)
![Build Result Details](./screenshots/12.PNG)
![Component Selection](./screenshots/13.PNG)
![Final Configuration](./screenshots/14.PNG)

</details>

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Contributors

- [Sumit4689](https://github.com/Sumit4689) - Project lead

## 🙏 Acknowledgements

- [D3.js](https://d3js.org/)
- [React](https://reactjs.org/)
- [MongoDB](https://www.mongodb.com/)
- [Express](https://expressjs.com/)
- [Tailwind CSS](https://tailwindcss.com/)
- [OpenRouter](https://openrouter.ai/)
