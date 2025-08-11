# Deploying Grammar Chatbot to Vercel

This guide provides step-by-step instructions for deploying both the backend (Node.js) and frontend (React) components of the Grammar Chatbot to Vercel.

## Prerequisites

1. A [Vercel](https://vercel.com) account
2. [Git](https://git-scm.com/) installed on your computer
3. [Node.js](https://nodejs.org/) installed on your computer
4. [Vercel CLI](https://vercel.com/docs/cli) (optional but recommended)

## Step 1: Deploy the Backend (Node.js Server)

1. **Push your code to GitHub**
   - Create a new GitHub repository
   - Push the server directory to this repository

2. **Deploy to Vercel**
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will automatically detect that it's a Node.js project
   - In the "Build and Output Settings" section:
     - Build Command: Leave as default
     - Output Directory: Leave as default
     - Install Command: `npm install`
   - In the "Environment Variables" section, add:
     - `GEMINI_API_KEY`: Your Google Gemini API key
   - Click "Deploy"

3. **Note your deployment URL**
   - After deployment completes, Vercel will provide a URL (e.g., `https://your-backend.vercel.app`)
   - Save this URL as you'll need it for the frontend configuration

## Step 2: Deploy the Frontend (React App)

1. **Update the API URL**
   - In the `.env.local` file, replace the placeholder URL with your actual backend URL:
     ```
     VITE_API_URL=https://your-backend.vercel.app/chat
     ```

2. **Push your code to GitHub**
   - Create a new GitHub repository
   - Push the grammar-chatbot directory to this repository

3. **Deploy to Vercel**
   - Go to [Vercel Dashboard](https://vercel.com/dashboard)
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will automatically detect that it's a React project
   - In the "Build and Output Settings" section:
     - Build Command: `npm run build`
     - Output Directory: `dist`
     - Install Command: `npm install`
   - Click "Deploy"

## Step 3: Test Your Deployment

1. Visit your frontend URL provided by Vercel
2. Test the chatbot by asking questions
3. Verify that the frontend can communicate with the backend

## Troubleshooting

- **CORS Issues**: If you encounter CORS errors, check that your backend is properly configured to accept requests from your frontend domain.
- **API Key Issues**: Ensure your Gemini API key is correctly set in the Vercel environment variables.
- **File Loading Issues**: Make sure the `na7w.txt` file is properly included in your backend deployment.

## Additional Resources

- [Vercel Documentation](https://vercel.com/docs)
- [Deploying Node.js to Vercel](https://vercel.com/guides/using-express-with-vercel)
- [Deploying React to Vercel](https://vercel.com/guides/deploying-react-with-vercel)