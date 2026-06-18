# TimesHRM - Time Travel HR Management System

A production-ready, self-hosted HR management web application for small to midsize companies. Built with modern technologies and designed for easy deployment.

## Features

### Core HR Management
- **Employee Management**: Store and manage employee personal info, documents, qualifications, and company structure
- **Attendance & Timesheets**: Check-in/check-out tracking, attendance reports, timesheet management
- **Leave Management**: Request leave, track leave balance, approval workflows
- **Payroll**: Basic payroll processing with salary slips and payment records
- **Employee Directory**: Searchable employee directory with contact information
- **Team & Projects**: Organize employees by teams and projects
- **Reports & Analytics**: Comprehensive HR reports and dashboards

### User Roles
- **Admin**: Full system access, employee management, leave approvals, reports, system configuration
- **Manager**: Manage team members, approve leave for their team, view team reports
- **Employee**: Personal profile access, check-in/out, request leave, view own records and salary slips

### Dashboard
- Company overview and key metrics
- Attendance summary
- Leave status and pending approvals
- Recent activities
- Quick action buttons

## Quick Start

### Prerequisites
- Docker & Docker Compose (recommended)
- Node.js 18+ and npm (for local development)
- PostgreSQL 14+ (if running without Docker)

### Using Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/ahfazfaridi/TimesHRM.git
cd TimesHRM

# Copy environment file and configure if needed
cp .env.example .env

# Start all services
docker-compose up -d

# Initialize database with sample data
docker-compose exec api npm run seed

# Application will be available at http://localhost:3000
```

### Local Development Setup

```bash
# Backend setup
cd backend
npm install

# Create .env file
cp .env.example .env
# Edit .env with your database credentials

# Run migrations
npm run migrate

# Seed sample data
npm run seed

# Start backend (runs on port 5000)
npm run dev

# Frontend setup (in a new terminal)
cd frontend
npm install

# Start frontend (runs on port 3000)
npm start
```

## Default Credentials

**Admin Account:**
- Email: admin@timeshrm.local
- Password: Admin@123456

**Test Manager Account:**
- Email: manager@timeshrm.local
- Password: Manager@123456

**Test Employee Account:**
- Email: employee@timeshrm.local
- Password: Employee@123456

> ⚠️ Change these credentials immediately in production!

## Project Structure

```
TimesHRM/
├── backend/                 # Node.js/Express API server
│   ├── src/
│   │   ├── config/         # Database and app configuration
│   │   ├── controllers/    # Request handlers
│   │   ├── models/         # Database models
│   │   ├── routes/         # API routes
│   │   ├── middleware/     # Auth, validation, etc.
│   │   ├── services/       # Business logic
│   │   ├── utils/          # Helper functions
│   │   ├── migrations/     # Database migrations
│   │   └── seeds/          # Sample data
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/                # React SPA
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── services/       # API client
│   │   ├── store/          # Redux state management
│   │   ├── hooks/          # Custom React hooks
│   │   ├── styles/         # Global styles
│   │   └── App.js
│   ├── public/
│   ├── .env.example
│   └── package.json
├── docker-compose.yml       # Multi-container setup
├── Dockerfile.backend       # Backend container
├── Dockerfile.frontend      # Frontend container
├── nginx.conf              # Reverse proxy config
└── scripts/                # Deployment and utility scripts
```

## Environment Configuration

See `.env.example` files in backend and frontend directories for all available configuration options.

### Key Backend Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `JWT_SECRET`: Secret key for JWT tokens
- `NODE_ENV`: Environment (development, production)
- `PORT`: Backend server port (default: 5000)
- `FRONTEND_URL`: Frontend URL for CORS

### Key Frontend Environment Variables
- `REACT_APP_API_URL`: Backend API URL
- `REACT_APP_ENV`: Environment (development, production)

## API Documentation

API documentation is available at `/api-docs` when the backend is running (Swagger UI).

### Main API Endpoints

**Authentication**
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh token
- `GET /api/auth/me` - Get current user

**Employees**
- `GET /api/employees` - List employees
- `GET /api/employees/:id` - Get employee details
- `POST /api/employees` - Create employee (Admin only)
- `PUT /api/employees/:id` - Update employee
- `DELETE /api/employees/:id` - Delete employee (Admin only)

**Attendance**
- `POST /api/attendance/check-in` - Check in
- `POST /api/attendance/check-out` - Check out
- `GET /api/attendance/today` - Today's attendance
- `GET /api/attendance/report` - Attendance report

**Leave**
- `GET /api/leave/requests` - List leave requests
- `POST /api/leave/requests` - Create leave request
- `GET /api/leave/balance` - Check leave balance
- `PUT /api/leave/requests/:id/approve` - Approve leave
- `PUT /api/leave/requests/:id/reject` - Reject leave

**Payroll**
- `GET /api/payroll/salaries` - List salaries
- `GET /api/payroll/salary-slips` - Salary slips
- `POST /api/payroll/process-salary` - Process salary (Admin only)

**Reports**
- `GET /api/reports/attendance` - Attendance reports
- `GET /api/reports/leave` - Leave reports
- `GET /api/reports/payroll` - Payroll reports
- `GET /api/reports/dashboard` - Dashboard metrics

## Database Schema

The application uses PostgreSQL with the following main entities:

- **users**: User accounts with roles
- **employees**: Employee information and personal details
- **attendance**: Daily check-in/check-out records
- **leave_requests**: Leave request tracking
- **leave_types**: Configured leave types (Annual, Sick, etc.)
- **payroll**: Salary processing records
- **teams**: Team/department organization
- **documents**: Employee documents storage
- **qualifications**: Employee certifications and education

## Deployment

### Production Deployment with Docker

```bash
# Build images
docker-compose build

# Deploy
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Manual Production Setup

1. Set up PostgreSQL database
2. Configure environment variables
3. Run database migrations: `npm run migrate`
4. Build frontend: `npm run build`
5. Start backend: `npm start`
6. Serve frontend with nginx or similar

## Development

### Running Tests

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

### Database Migrations

```bash
# Create new migration
npm run migrate:create migration_name

# Run migrations
npm run migrate

# Rollback last migration
npm run migrate:rollback
```

### Seeding Sample Data

```bash
npm run seed
```

## Troubleshooting

### Database Connection Issues
- Verify PostgreSQL is running
- Check `DATABASE_URL` environment variable
- Ensure database exists and user has permissions

### Port Already in Use
- Backend default: 5000
- Frontend default: 3000
- Change ports in `.env` files if needed

### Docker Issues
- Ensure Docker daemon is running
- Check logs: `docker-compose logs -f`
- Rebuild: `docker-compose build --no-cache`

## Tech Stack

**Backend:**
- Node.js with Express.js
- PostgreSQL database
- JWT authentication
- Sequelize ORM
- Joi validation

**Frontend:**
- React 18
- Redux for state management
- Axios for HTTP client
- React Router for routing
- Material-UI or Bootstrap for UI
- Chart.js for reports and analytics

**DevOps:**
- Docker & Docker Compose
- Nginx reverse proxy
- PostgreSQL

## Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Role-based access control (RBAC)
- Input validation and sanitization
- CORS configuration
- SQL injection prevention (Sequelize ORM)
- XSS protection
- Rate limiting on API endpoints

## License

MIT License - See LICENSE file for details

## Contributing

Contributions are welcome! Please feel free to submit pull requests.

## Support

For issues, questions, or suggestions, please open an issue on GitHub.

## Roadmap

- [ ] Advanced reporting and analytics
- [ ] Employee self-service portal enhancements
- [ ] Mobile app (React Native)
- [ ] Email notifications and reminders
- [ ] Integration with third-party services
- [ ] Multi-language support
- [ ] Performance optimization
- [ ] Advanced security features
