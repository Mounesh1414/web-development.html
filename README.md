# LMS Unified Frontend

A comprehensive, unified Learning Management System (LMS) frontend combining the best features from three separate implementations: LMS-Aron-Rekshi, LMS-gokul, and LMS-Babikshah.

## 🚀 Features

### Unified Features
- **Multi-Role System**: Super Admin, Institute Admin, Trainer, Student, Support
- **Centralized Authentication**: Unified login/registration system with role-based routing
- **Responsive Design**: Mobile-friendly interface with Tailwind CSS
- **Modern Tech Stack**: React 19, Vite, Tailwind CSS, React Router
- **API Integration**: Comprehensive API service layer with Axios
- **Custom Hooks**: Utility hooks for forms, pagination, and data fetching

### Role-Based Features

#### 👨‍💼 Super Admin
- System-wide analytics and reporting
- College/Institute management
- Trainer and Student oversight
- System settings and configuration
- Program management

#### 🏢 Institute Admin
- Student management
- Trainer management
- Course assignment
- Batch management
- Performance reports
- Attendance tracking

#### 👨‍🏫 Trainer
- Course creation and management
- Lesson builder
- Assessment creation
- Student progress tracking
- Attendance management
- Grade management

#### 👨‍🎓 Student
- Course learning and progress
- Assignment submissions
- Test/Assessment attempts
- Certificate tracking
- Performance viewing

#### 🆘 Support
- Ticket management
- User support
- Query handling

## 📋 Project Structure

```
LMS-Unified/
├── src/
│   ├── components/
│   │   ├── layout/              # Header, Sidebar, MainLayout
│   │   ├── common/              # Reusable components
│   │   ├── Auth/                # Authentication components
│   │   ├── SuperAdmin/          # Super Admin specific
│   │   ├── InstituteAdmin/      # Institute Admin specific
│   │   ├── Trainer/             # Trainer specific
│   │   ├── Student/             # Student specific
│   │   └── Support/             # Support specific
│   ├── context/                 # React Context (Auth)
│   ├── hooks/                   # Custom React hooks
│   ├── services/                # API services
│   ├── utils/                   # Helper functions
│   ├── styles/                  # Global CSS
│   ├── App.jsx                  # Main App component
│   └── main.jsx                 # Entry point
├── public/                      # Static assets
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── eslint.config.js
```

## 🛠️ Tech Stack

- **Frontend Framework**: React 19.2.0
- **Build Tool**: Vite 7.2.4
- **Styling**: Tailwind CSS 3.4.19
- **Routing**: React Router 7.13.0
- **HTTP Client**: Axios 1.13.4
- **Icons**: Lucide React 0.563.0
- **Charts**: Recharts 3.7.0
- **CSS Processor**: PostCSS with Autoprefixer

## 📦 Installation

1. **Clone or navigate to the project**
   ```bash
   cd LMS-Unified
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   ```bash
   # Create .env file
   echo "VITE_API_URL=http://localhost:3000/api" > .env
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

5. **Build for production**
   ```bash
   npm run build
   ```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run preview` - Preview production build
- `npm run format` - Format code with Prettier

## 🔐 Authentication

### Login Credentials (Demo)

```
Super Admin:
  Email: admin@example.com
  Password: password123

Trainer:
  Email: trainer@example.com
  Password: password123

Student:
  Email: student@example.com
  Password: password123
```

## 📡 API Integration

The application uses Axios with interceptors for:
- Automatic token injection in request headers
- Automatic logout on 401 Unauthorized
- Centralized error handling

**API Base URL**: `http://localhost:3000/api` (configurable via environment)

## 🎨 Common Components

### UI Components
- `Card` - Container component
- `Button` - Customizable button
- `Table` - Data table with sorting
- `Alert` - Alert messages
- `Modal` - Modal dialog
- `Badge` - Status badges

### Custom Hooks
- `useFetch()` - Data fetching hook
- `useForm()` - Form handling hook
- `usePagination()` - Pagination hook
- `useAuth()` - Authentication hook

## 📚 Utility Functions

### Formatters
- `formatDate()` - Date formatting
- `formatDateTime()` - DateTime formatting
- `formatCurrency()` - Currency formatting
- `truncateString()` - String truncation
- `formatRoleString()` - Role name formatting

### Validators
- `validateEmail()` - Email validation
- `validatePassword()` - Password validation
- `validatePhoneNumber()` - Phone validation
- `validateForm()` - Form validation

## 🚀 Deployment

### Vercel
```bash
npm run build
# Deploy the dist/ folder
```

### GitHub Pages
```bash
npm run build
# Push dist/ folder to gh-pages branch
```

### Docker
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 5173
CMD ["npm", "run", "preview"]
```

## 📝 Environment Variables

```env
VITE_API_URL=http://localhost:3000/api
VITE_APP_NAME=LMS Unified
VITE_APP_VERSION=1.0.0
```

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Run eslint: `npm run lint`
4. Commit with clear messages
5. Push and create a Pull Request

## 📄 License

This project is part of a Learning Management System initiative.

## 🆘 Support

For issues or questions:
1. Check existing GitHub issues
2. Create a new issue with detailed information
3. Contact the development team

## 📈 Roadmap

- [ ] TypeScript migration
- [ ] Jest/React Testing Library setup
- [ ] E2E testing with Cypress
- [ ] Dark mode support
- [ ] Internationalization (i18n)
- [ ] Progressive Web App (PWA)
- [ ] Advanced analytics dashboard
- [ ] Real-time notifications
- [ ] Video streaming integration

## 🎯 Performance Optimization

- Code splitting by role
- Lazy loading components
- Image optimization
- CSS minification
- Tree shaking

---

**Version**: 1.0.0  
**Last Updated**: February 2026
