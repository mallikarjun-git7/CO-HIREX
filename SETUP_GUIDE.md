# JobMatch - AI Job Portal Setup Guide

## Overview
JobMatch is a comprehensive AI-powered job portal system with the following features:
- User authentication with persistent credential storage
- Job listings with search functionality
- AI-powered resume analyzer using Gemini API
- AI aptitude test generator with 10 unique questions
- User profile and settings management
- Professional dark theme with animations

## Prerequisites
- Node.js 18+ installed
- Gemini API key (get it from [Google AI Studio](https://makersuite.google.com/app/apikey))

## Installation & Setup

### 1. Clone or Download the Project
\`\`\`bash
git clone <repository-url>
cd projectboltsb1uscwtphx
\`\`\`

### 2. Install Dependencies
\`\`\`bash
npm install
\`\`\`

### 3. Configure Environment Variables

Create a `.env.local` file in the root directory:

\`\`\`env
# Gemini API Configuration
NEXT_PUBLIC_GEMINI_API_KEY=your_gemini_api_key_here

# Application Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
\`\`\`

**How to get your Gemini API Key:**
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Click "Create API Key"
3. Copy the generated key
4. Paste it in the `.env.local` file

### 4. Run the Development Server
\`\`\`bash
npm run dev
\`\`\`

The application will be available at `http://localhost:3000`

## Features & Usage

### Home Page
- Landing page with feature highlights
- Login and signup functionality
- Animated background elements
- Responsive design

### Authentication
- **Sign Up**: Create a new account with email and password
- **Sign In**: Login with existing credentials
- Credentials are stored in browser localStorage
- Persistent sessions across page refreshes

### Dashboard
After login, access:
- **Job Listings**: Browse and search job opportunities
- **Resume Analyzer**: Upload/paste resume for AI analysis
- **Aptitude Test**: Take AI-generated interview questions
- **Profile**: Manage user information and skills
- **Settings**: Configure preferences and notifications

### Job Listings
- Search by job title, company, or skills
- View job details including salary and requirements
- Apply to positions

### Resume Analyzer
- Upload resume files (PDF, DOC, DOCX, TXT)
- Or paste resume text directly
- Get AI-powered analysis including:
  - Overall score (1-10)
  - Strengths identification
  - Improvement suggestions
  - Detailed feedback

### Aptitude Test
- Select difficulty level (Easy, Medium, Hard)
- Answer 10 AI-generated interview questions
- Get instant results with:
  - Overall percentage score
  - Category-wise performance breakdown
  - Ability to retake the test

### User Profile
- Edit personal information
- Manage skills and experience
- Add education details
- View profile information

### Settings
- Notification preferences
- Language selection
- Privacy level control
- Account management

## API Endpoints

### Resume Analysis
**POST** `/api/analyze-resume`
\`\`\`json
{
  "resumeText": "Your resume content here"
}
\`\`\`

### Question Generation
**POST** `/api/generate-questions`
\`\`\`json
{
  "difficulty": "medium",
  "count": 10
}
\`\`\`

### Authentication
**POST** `/api/auth/login`
\`\`\`json
{
  "email": "user@example.com",
  "password": "password123"
}
\`\`\`

**POST** `/api/auth/register`
\`\`\`json
{
  "name": "John Doe",
  "email": "user@example.com",
  "password": "password123"
}
\`\`\`

## Deployment

### Deploy to Vercel
1. Push your code to GitHub
2. Go to [Vercel](https://vercel.com)
3. Import your repository
4. Add environment variables in Vercel dashboard:
   - `NEXT_PUBLIC_GEMINI_API_KEY`
   - `NEXT_PUBLIC_APP_URL`
5. Deploy

### Deploy to Other Platforms
The application can be deployed to any platform that supports Next.js:
- Netlify
- AWS Amplify
- DigitalOcean
- Heroku
- Railway

## Troubleshooting

### Gemini API Key Not Working
- Verify the key is correctly copied from Google AI Studio
- Ensure the key is in `.env.local` file
- Restart the development server after adding the key

### Login Issues
- Clear browser localStorage: `localStorage.clear()`
- Check browser console for error messages
- Ensure you're using the correct email/password

### Resume Analysis Failing
- Check that Gemini API key is configured
- Ensure resume text is not empty
- Try with a shorter resume first

### Questions Not Generating
- Verify Gemini API key is set
- Check network connection
- Try selecting a different difficulty level

## Technology Stack
- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui
- **AI**: Google Generative AI (Gemini)
- **Storage**: Browser localStorage
- **Animations**: Custom CSS animations

## File Structure
\`\`\`
app/
├── page.tsx                 # Home page with login
├── dashboard/page.tsx       # Dashboard
├── jobs/page.tsx           # Job listings
├── resume-analyzer/page.tsx # Resume analyzer
├── aptitude-test/page.tsx   # Aptitude test
├── profile/page.tsx        # User profile
├── settings/page.tsx       # Settings
├── api/
│   ├── analyze-resume/route.ts
│   ├── generate-questions/route.ts
│   └── auth/
│       ├── login/route.ts
│       └── register/route.ts
├── globals.css             # Global styles with animations
└── layout.tsx              # Root layout
\`\`\`

## Future Enhancements
- Database integration (Supabase/PostgreSQL)
- Email verification
- Password reset functionality
- Job application tracking
- Resume templates
- Interview preparation guides
- Real-time notifications
- Social sharing features

## Support
For issues or questions, please check the troubleshooting section or create an issue in the repository.

## License
This project is open source and available under the MIT License.
