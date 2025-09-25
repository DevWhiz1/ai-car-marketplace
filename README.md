# 🚗 Vehiql - AI-Powered Car Marketplace

A modern, full-stack car marketplace built with Next.js 15, featuring AI-powered car analysis, test drive bookings, and comprehensive admin management.

## ✨ Features

### 🎯 Core Features
- **AI-Powered Car Analysis** - Upload car images and get instant analysis using Google Gemini AI
- **Advanced Search & Filtering** - Find cars by make, model, year, price, body type, and more
- **Test Drive Booking System** - Schedule and manage test drive appointments
- **User Authentication** - Secure login/signup with Clerk
- **Admin Dashboard** - Complete car and booking management
- **Responsive Design** - Mobile-first design with Tailwind CSS
- **Real-time Updates** - Live data synchronization across the platform

### 🔧 Technical Features
- **Modern Stack** - Next.js 15, React 19, TypeScript
- **Database** - PostgreSQL with Prisma ORM
- **File Storage** - Supabase for image storage
- **Security** - ArcJet protection and rate limiting
- **UI Components** - shadcn/ui component library
- **Form Handling** - React Hook Form with Zod validation

## 🚀 Tech Stack

- **Frontend**: Next.js 15, React 19, Tailwind CSS
- **Backend**: Next.js API Routes, Server Actions
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: Clerk
- **File Storage**: Supabase
- **AI Integration**: Google Gemini AI
- **Security**: ArcJet
- **UI Components**: shadcn/ui, Radix UI
- **Deployment**: Vercel (recommended)

## 📋 Prerequisites

- Node.js 18+ 
- PostgreSQL database
- Clerk account for authentication
- Supabase account for file storage
- Google AI Studio account for Gemini API
- ArcJet account for security

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ai-car-marketplace.git
   cd ai-car-marketplace
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory with the following variables:

   ```env
   # Database
   DATABASE_URL="postgresql://username:password@localhost:5432/car_marketplace"
   DIRECT_URL="postgresql://username:password@localhost:5432/car_marketplace"

   # Clerk Authentication
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_clerk_publishable_key"
   CLERK_SECRET_KEY="your_clerk_secret_key"
   NEXT_PUBLIC_CLERK_SIGN_IN_URL="/sign-in"
   NEXT_PUBLIC_CLERK_SIGN_UP_URL="/sign-up"
   NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL="/"
   NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL="/"

   # Supabase
   NEXT_PUBLIC_SUPABASE_URL="your_supabase_url"
   NEXT_PUBLIC_SUPABASE_ANON_KEY="your_supabase_anon_key"

   # Google Gemini AI
   GEMINI_API_KEY="your_gemini_api_key"

   # ArcJet Security
   ARCJET_KEY="your_arcjet_key"
   ```

4. **Set up the database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🏗️ Project Structure

```
ai-car-marketplace/
├── app/                          # Next.js app directory
│   ├── (admin)/                  # Admin routes
│   │   └── admin/               # Admin dashboard
│   ├── (auth)/                  # Authentication routes
│   │   ├── sign-in/            # Sign in page
│   │   └── sign-up/            # Sign up page
│   └── (main)/                  # Main application routes
│       ├── cars/               # Car listing and details
│       ├── reservations/       # User reservations
│       └── saved-cars/         # Saved cars
├── actions/                     # Server actions
│   ├── admin.js               # Admin operations
│   ├── cars.js                # Car management
│   ├── test-drive.js          # Test drive booking
│   └── ...
├── components/                 # Reusable components
│   ├── ui/                    # shadcn/ui components
│   ├── car-card.jsx           # Car display component
│   ├── header.jsx             # Navigation header
│   └── ...
├── lib/                       # Utility libraries
│   ├── prisma.js              # Database connection
│   ├── supabase.js            # Supabase client
│   ├── checkUser.js           # User authentication
│   └── ...
├── prisma/                    # Database schema and migrations
│   └── schema.prisma          # Prisma schema
└── public/                    # Static assets
    ├── logo.png              # Application logo
    └── ...
```

## 🎨 Key Features Explained

### AI-Powered Car Analysis
- Upload car images and get instant analysis
- Extracts make, model, year, color, price estimation
- Uses Google Gemini AI for intelligent image processing
- Confidence scoring for analysis accuracy

### Test Drive Management
- Book test drives with date and time selection
- Admin can manage all bookings
- Status tracking (Pending, Confirmed, Completed, Cancelled)
- Email notifications (can be added)

### Admin Dashboard
- Complete car inventory management
- Test drive booking oversight
- User management
- Analytics and reporting

### User Experience
- Responsive design for all devices
- Fast search and filtering
- Save favorite cars
- Easy booking process

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npx prisma studio` - Open Prisma Studio
- `npx prisma generate` - Generate Prisma client
- `npx prisma db push` - Push schema changes to database

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy!

### Other Platforms
The app can be deployed to any platform that supports Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 🔒 Security Features

- **ArcJet Protection** - Rate limiting and bot detection
- **Clerk Authentication** - Secure user management
- **Input Validation** - Zod schema validation
- **SQL Injection Protection** - Prisma ORM
- **XSS Protection** - React's built-in protection
- **CSRF Protection** - Next.js built-in protection

## 📱 Mobile Responsiveness

The application is fully responsive and optimized for:
- 📱 Mobile phones (320px+)
- 📱 Tablets (768px+)
- 💻 Desktop (1024px+)
- 🖥️ Large screens (1440px+)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [RoadsideCoder](https://youtube.com/@RoadsideCoder) for the amazing tutorial
- [shadcn/ui](https://ui.shadcn.com/) for the beautiful components
- [Clerk](https://clerk.com/) for authentication
- [Supabase](https://supabase.com/) for file storage
- [Google AI](https://ai.google.dev/) for Gemini API

## 📞 Support

If you have any questions or need help, please:
- Open an issue on GitHub
- Check the documentation
- Contact the maintainers

---

Made with 💗 by Ahmad Bajwa

**Happy Coding! 🚀**