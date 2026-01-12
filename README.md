# Flipkart Clone - E-commerce Application

A full-stack e-commerce application built with React, Vite, Express.js, and Supabase.

## Features

- 🛍️ Product browsing and search
- 🛒 Shopping cart functionality
- 💳 Payment integration with Razorpay
- 👤 User authentication (Email/Password & Google OAuth)
- 📱 Fully responsive design
- 🎨 Modern UI/UX

## Tech Stack

### Frontend
- React 19
- Vite
- React Router DOM
- Tailwind CSS
- Lucide React (Icons)
- Supabase (Backend as a Service)

### Backend
- Express.js
- Razorpay (Payment Gateway)
- CORS, Helmet, Morgan

## Project Structure

```
Filpkart/
├── client/          # Frontend React application
│   ├── src/
│   │   ├── components/   # Reusable components
│   │   ├── pages/       # Page components
│   │   ├── context/     # React Context providers
│   │   ├── hooks/       # Custom React hooks
│   │   └── lib/         # Utility libraries
│   └── public/          # Static assets
├── server/          # Backend Express server
│   └── index.js     # Server entry point
└── netlify.toml     # Netlify configuration
```

## Setup Instructions

### Prerequisites
- Node.js 18+ installed
- npm or yarn package manager
- Supabase account
- Razorpay account (for payments)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Filpkart
   ```

2. **Install frontend dependencies**
   ```bash
   cd client
   npm install
   ```

3. **Install backend dependencies**
   ```bash
   cd ../server
   npm install
   ```

4. **Configure environment variables**

   Create `client/.env` file:
   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
   VITE_API_URL=http://localhost:5000
   ```

   Create `server/.env` file:
   ```env
   PORT=5000
   RAZORPAY_KEY_ID=your_razorpay_key_id
   RAZORPAY_KEY_SECRET=your_razorpay_key_secret
   ```

5. **Set up Supabase**
   - Create a new project on [Supabase](https://supabase.com)
   - Run the SQL schema from `supabase_schema.sql`
   - Get your project URL and anon key from Settings > API

6. **Run the development servers**

   Terminal 1 (Backend):
   ```bash
   cd server
   node index.js
   ```

   Terminal 2 (Frontend):
   ```bash
   cd client
   npm run dev
   ```

7. **Access the application**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:5000

## Deployment to Netlify

### Prerequisites
- Netlify account
- Backend server deployed (e.g., on Heroku, Railway, or Render)

### Steps

1. **Build the frontend**
   ```bash
   cd client
   npm run build
   ```

2. **Deploy to Netlify**
   - Option A: Via Netlify CLI
     ```bash
     npm install -g netlify-cli
     netlify deploy --prod
     ```
   
   - Option B: Via Netlify Dashboard
     - Connect your Git repository
     - Set build settings:
       - Base directory: `client`
       - Build command: `npm run build`
       - Publish directory: `client/dist`

3. **Configure Environment Variables in Netlify**
   - Go to Site settings > Environment variables
   - Add all variables from `client/.env`:
     - `VITE_SUPABASE_URL`
     - `VITE_SUPABASE_ANON_KEY`
     - `VITE_RAZORPAY_KEY_ID`
     - `VITE_API_URL` (your deployed backend URL)

4. **Update API URL**
   - Set `VITE_API_URL` to your deployed backend server URL
   - Example: `https://your-backend.herokuapp.com`

## Environment Variables

### Frontend (.env)
- `VITE_SUPABASE_URL` - Your Supabase project URL
- `VITE_SUPABASE_ANON_KEY` - Your Supabase anonymous key
- `VITE_RAZORPAY_KEY_ID` - Your Razorpay key ID
- `VITE_API_URL` - Backend API URL (default: http://localhost:5000)

### Backend (.env)
- `PORT` - Server port (default: 5000)
- `RAZORPAY_KEY_ID` - Your Razorpay key ID
- `RAZORPAY_KEY_SECRET` - Your Razorpay key secret

## Scripts

### Frontend
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Important Notes

- The backend server needs to be deployed separately (Netlify only hosts static sites)
- For production, update `VITE_API_URL` to your deployed backend URL
- Ensure CORS is properly configured on your backend server
- Razorpay keys should be different for test and production environments

## License

MIT
