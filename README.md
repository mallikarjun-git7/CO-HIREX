# JobMatch - AI-Powered Job Portal

A modern, professional job portal system with AI-powered features including resume analysis, aptitude testing, and job listings.

## Features

### Core Features
- **Job Listings**: Browse and search job opportunities from top companies
- **Resume Analyzer**: AI-powered resume analysis with scoring (1-10) and improvement suggestions
- **Aptitude Test Generator**: Dynamic AI-generated interview questions with difficulty levels
- **User Authentication**: Secure login system with profile management
- **User Dashboard**: Centralized hub for accessing all features

### User Management
- **Profile Management**: Edit and manage user information, skills, and experience
- **Settings**: Customize notifications, language preferences, and privacy settings
- **Account Management**: Secure account deletion and logout functionality

## Technology Stack

### Frontend
- **Framework**: Next.js 15+ with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **State Management**: React Hooks with localStorage

### Backend & AI
- **API Routes**: Next.js API routes
- **AI Integration**: Groq API (Mixtral-8x7b-32768)
- **AI SDK**: Vercel AI SDK

## Project Structure

\`\`\`
app/
├── page.tsx                 # Home page with login
├── dashboard/page.tsx       # Main dashboard
├── jobs/page.tsx           # Job listings page
├── resume-analyzer/page.tsx # Resume analyzer
├── aptitude-test/page.tsx   # Aptitude test
├── profile/page.tsx         # User profile
├── settings/page.tsx        # User settings
├── api/
│   ├── generate-questions/route.ts  # AI question generation
│   └── analyze-resume/route.ts      # AI resume analysis
├── layout.tsx              # Root layout
├── globals.css             # Global styles
└── not-found.tsx           # 404 page

components/
└── ui/                     # shadcn/ui components
\`\`\`

## Getting Started

### Prerequisites
- Node.js 18+
- npm or pnpm

### Installation

1. Clone the repository
2. Install dependencies:
\`\`\`bash
npm install
\`\`\`

3. Set up environment variables:
Create a `.env.local` file with:
\`\`\`
GROQ_API_KEY=your_groq_api_key
\`\`\`

4. Run the development server:
\`\`\`bash
npm run dev
\`\`\`

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## Usage

### Home Page
- View platform features and benefits
- Sign in with email and password
- Access the about section

### Dashboard
- Quick access to all features
- Navigate to jobs, resume analyzer, or aptitude test
- Access profile and settings

### Job Listings
- Search jobs by title, company, or skills
- View job details and requirements
- Apply to positions

### Resume Analyzer
- Upload resume or paste text
- Get AI-powered analysis
- Receive score and improvement suggestions

### Aptitude Test
- Select difficulty level (Easy, Medium, Hard)
- Answer AI-generated questions
- View detailed results and category breakdown

### Profile
- View and edit personal information
- Manage skills and experience
- Update professional details

### Settings
- Configure notification preferences
- Select language and privacy settings
- Manage account

## API Endpoints

### Generate Questions
**POST** `/api/generate-questions`

Request:
\`\`\`json
{
  "difficulty": "medium",
  "count": 5
}
\`\`\`

Response:
\`\`\`json
{
  "questions": [
    {
      "question": "...",
      "options": ["...", "...", "...", "..."],
      "correctAnswer": 0,
      "category": "...",
      "explanation": "..."
    }
  ]
}
\`\`\`

### Analyze Resume
**POST** `/api/analyze-resume`

Request:
\`\`\`json
{
  "resumeText": "..."
}
\`\`\`

Response:
\`\`\`json
{
  "analysis": {
    "score": 7.5,
    "strengths": ["..."],
    "improvements": ["..."],
    "overallFeedback": "..."
  }
}
\`\`\`

## Features in Detail

### AI Resume Analyzer
- Analyzes resume content using Groq AI
- Provides score from 1-10
- Lists strengths and areas for improvement
- Gives detailed feedback for enhancement

### AI Aptitude Test Generator
- Generates unique questions each time
- Covers multiple technical topics
- Three difficulty levels
- Instant results with category breakdown
- Fallback to mock questions if API fails

### Job Search
- Real-time search filtering
- Filter by title, company, or skills
- View salary ranges and requirements

## Design

The application features a modern, professional dark theme with:
- Gradient backgrounds (slate to darker slate)
- Blue/cyan/purple accent colors
- Smooth transitions and hover effects
- Responsive grid layouts
- Clean typography with semantic HTML
- Accessibility-focused design

## Data Persistence

User data is stored in browser localStorage:
- User authentication data
- User profile information
- User settings and preferences

## Error Handling

- Graceful fallbacks for API failures
- Mock data for testing
- User-friendly error messages
- 404 page for invalid routes

## Future Enhancements

- Backend database integration (Supabase/Neon)
- Real job listings API integration
- Email notifications
- Advanced filtering and recommendations
- User portfolio showcase
- Interview preparation guides
- Salary negotiation tools
- Company reviews and ratings

## Deployment

### Deploy to Vercel

1. Push code to GitHub
2. Connect repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy

\`\`\`bash
vercel deploy
\`\`\`

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Support

For issues or questions, please open an issue on GitHub or contact the development team.

---

Built with Next.js, TypeScript, Tailwind CSS, and Groq AI
