# Gym & Fitness Management System

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-008CDD?style=for-the-badge&logo=stripe&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Comprehensive gym management with membership, class scheduling, trainer management, and billing**

[Documentation](#) · [Quick Start](#) · [Features](#) · [Contributing](#)

</div>

---

## 🎯 Overview

A comprehensive gym and fitness management system designed for gyms, fitness centers, and health clubs. Features include membership management, class scheduling, trainer management, billing, member portal, attendance tracking, and comprehensive analytics. Built to manage fitness facilities from small studios to large multi-location gyms.

### Key Features

- 👥 **Membership Management**: Complete member lifecycle
- 📅 **Class Scheduling**: Group fitness class management
- 💪 **Trainer Management**: Staff and trainer scheduling
- 💰 **Billing & Payments**: Automated billing system
- 📊 **Analytics Dashboard**: Business insights
- 📱 **Mobile Apps**: iOS and Android for members
- 🔔 **Notifications**: Automated reminders
- 🏋️ **Workout Tracking**: Member progress tracking
- 📈 **Reports**: Comprehensive reporting
- 🌐 **Multi-Location**: Support for multiple gyms

---

## ✨ Features

### Membership Management

**Membership Features**
- Member registration
- Membership plans
- Member profiles
- Membership renewals
- Membership freezes
- Membership transfers
- Guest passes
- Family memberships

**Membership Plans**
- Monthly plans
- Annual plans
- Day passes
- Class packages
- Personal training packages
- Custom plans
- Trial memberships

**Member Portal**
- View membership
- Book classes
- View schedule
- Track workouts
- Make payments
- Update profile
- View attendance

### Class Scheduling

**Class Features**
- Class creation
- Class scheduling
- Recurring classes
- Class capacity
- Waitlist management
- Class cancellation
- Substitute instructors
- Class categories

**Class Types**
- Yoga
- Pilates
- Spinning
- Zumba
- CrossFit
- HIIT
- Boxing
- Dance
- Custom classes

**Class Booking**
- Online booking
- Mobile booking
- Walk-in booking
- Waitlist
- Cancellation
- No-show tracking
- Booking history

### Trainer Management

**Trainer Features**
- Trainer profiles
- Certifications
- Specializations
- Availability
- Schedule management
- Performance tracking
- Client assignments
- Commission tracking

**Trainer Scheduling**
- Class assignments
- Personal training sessions
- Availability calendar
- Time-off requests
- Shift management

### Personal Training

**PT Features**
- Session booking
- Package management
- Progress tracking
- Workout plans
- Nutrition plans
- Goal setting
- Assessment tracking
- Client notes

### Billing & Payments

**Billing Features**
- Automated billing
- Recurring payments
- Payment processing
- Invoice generation
- Payment history
- Refunds
- Late fees
- Payment reminders

**Payment Methods**
- Credit/Debit cards
- ACH transfers
- Cash
- Check
- Digital wallets

### Attendance Tracking

**Attendance Features**
- Check-in system
- Barcode scanning
- RFID cards
- Mobile check-in
- Attendance history
- Attendance reports
- Peak hours analysis

### Access Control

**Access Features**
- Door access control
- Member verification
- Guest management
- Access logs
- Restricted areas
- Time-based access
- Multi-location access

### Equipment Management

**Equipment Features**
- Equipment inventory
- Maintenance scheduling
- Maintenance logs
- Equipment status
- Replacement tracking
- Vendor management

### Nutrition & Meal Planning

**Nutrition Features**
- Meal plans
- Calorie tracking
- Macro tracking
- Recipe library
- Shopping lists
- Nutrition goals
- Progress tracking

### Workout Tracking

**Workout Features**
- Workout logging
- Exercise library
- Progress tracking
- Personal records
- Workout history
- Custom workouts
- Workout templates

### Body Measurements

**Measurement Features**
- Weight tracking
- Body fat percentage
- Measurements
- Progress photos
- BMI calculation
- Goal tracking
- Progress charts

### Challenges & Competitions

**Challenge Features**
- Fitness challenges
- Leaderboards
- Team challenges
- Rewards
- Badges
- Achievement tracking

### Member Communication

**Communication Features**
- Email notifications
- SMS notifications
- Push notifications
- In-app messaging
- Announcements
- Newsletters
- Event invitations

### Reporting & Analytics

**Gym Metrics**
- Total members
- Active members
- New members
- Retention rate
- Revenue
- Class attendance
- Peak hours
- Equipment usage

**Reports**
- Membership reports
- Revenue reports
- Attendance reports
- Class reports
- Trainer reports
- Financial reports
- Custom reports

### Point of Sale

**POS Features**
- Product sales
- Merchandise
- Supplements
- Beverages
- Inventory management
- Sales reports

### Marketing Tools

**Marketing Features**
- Lead management
- Email campaigns
- Referral program
- Promotions
- Discounts
- Trial offers
- Member retention

### Mobile Apps

**Mobile Features**
- Class booking
- Check-in
- Workout tracking
- Schedule viewing
- Payment management
- Push notifications
- Progress tracking

### Multi-Location Support

**Multi-Location Features**
- Multiple gyms
- Centralized management
- Location-specific pricing
- Cross-location access
- Consolidated reporting

---

## 🛠️ Tech Stack

### Backend

- **Node.js 20** - Runtime
- **Express.js** - Web framework
- **PostgreSQL** - Database
- **Redis** - Caching
- **Bull** - Job queue
- **Stripe** - Payment processing

### Frontend

- **React 18** - UI library
- **TypeScript** - Type safety
- **Redux Toolkit** - State management
- **Material-UI** - Components
- **Chart.js** - Analytics

### Infrastructure

- **Docker** - Containerization
- **Kubernetes** - Orchestration
- **AWS** - Cloud hosting

---

## 🚀 Getting Started

### Prerequisites

- Node.js >= 20.0.0
- PostgreSQL >= 14
- Redis >= 7.0.0

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Muhammad00Ahmed/GYM-FITNESS-MANAGEMENT-SYSTEM.git
cd GYM-FITNESS-MANAGEMENT-SYSTEM
```

2. **Install dependencies**
```bash
cd backend && npm install
cd ../frontend && npm install
```

3. **Environment Configuration**

Backend `.env`:
```env
NODE_ENV=development
PORT=5000
DATABASE_URL=postgresql://user:password@localhost:5432/gym
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_jwt_secret

# Stripe
STRIPE_SECRET_KEY=sk_test_your_stripe_key

# Twilio
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token

# SendGrid
SENDGRID_API_KEY=your_sendgrid_key
```

4. **Start services**
```bash
docker-compose up -d
```

5. **Access the system**
- Member Portal: http://localhost:3000
- Admin Dashboard: http://localhost:3000/admin
- Trainer Portal: http://localhost:3000/trainer
- API: http://localhost:5000

---

## 📊 Performance

- Manages 10,000+ members
- Handles 1,000+ classes/month
- Processes 50,000+ check-ins/month
- < 100ms API response
- 99.9% uptime SLA
- Scalable architecture

---

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📝 License

MIT License - see [LICENSE](LICENSE)

---

## 👨‍💻 Author

**Muhammad Ahmed**
- GitHub: [@Muhammad00Ahmed](https://github.com/Muhammad00Ahmed)
- Email: mahmedrangila@gmail.com

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ by Muhammad Ahmed

</div>