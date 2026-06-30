# MedGuard AI

An intelligent medication adherence and caregiver coordination platform, seamlessly integrated with **UiPath workflow automation** to streamline healthcare operations and improve patient outcomes.

## 🏥 Overview

MedGuard AI is a comprehensive healthcare management system that combines artificial intelligence with robotic process automation (RPA) to ensure medication compliance, facilitate caregiver coordination, and predict health risks before they become critical.

### Key Features

- **AI-Powered Medication Scanner** - Snap a picture of prescriptions or pill bottles; Gemini AI instantly extracts dosage, frequency, and instructions
- **Smart Scheduling System** - Customizable schedules from daily to complex intervals with confirmation tracking
- **Caregiver Monitoring Dashboard** - Real-time adherence monitoring for family members and healthcare providers
- **Predictive Analytics** - AI analyzes habits to predict health risks and suggest optimal schedules
- **Drug Interaction Checker** - Instant AI-powered warnings about dangerous medication combinations
- **Emergency SOS & Refills** - One-tap alerts with GPS and automated inventory tracking

## 🤖 UiPath Workflow Integration

MedGuard AI is designed to work seamlessly with UiPath RPA workflows, enabling healthcare organizations to automate critical processes:

### Automated Prescription Processing

UiPath bots can:
- Extract prescription data from electronic health records (EHR) systems
- Automatically populate medication schedules in MedGuard AI
- Process insurance verification and prior authorizations
- Sync with pharmacy management systems for refill automation

### Caregiver Notification Automation

- Automated escalation workflows when medications are missed
- Scheduled compliance reports sent to healthcare providers
- Integration with hospital paging systems for critical alerts
- Automated appointment scheduling based on medication adherence patterns

### Data Synchronization Workflows

- Bidirectional sync between MedGuard AI and hospital information systems
- Automated backup and compliance reporting generation
- Integration with billing systems for medication adherence incentives
- Real-time dashboard updates for care teams

### Example UiPath Use Cases

1. **Hospital Onboarding**: Automatically register new patients, assign default caregiver teams, and set up initial medication schedules
2. **Refill Management**: Monitor inventory levels and trigger automated refill requests to pharmacies when thresholds are reached
3. **Compliance Reporting**: Generate weekly/monthly adherence reports for insurance providers and regulatory bodies
4. **Emergency Response**: Integrate with hospital emergency systems to provide medication history during critical care

## 🛠️ Tech Stack

### Frontend
- **Next.js 16** - React framework with App Router
- **React 19** - UI library
- **TypeScript** - Type-safe development
- **Tailwind CSS 4** - Utility-first styling
- **shadcn/ui** - Pre-built component library
- **GSAP** - Advanced animations
- **Framer Motion** - Motion components
- **Recharts** - Data visualization
- **Lucide React** - Icon library

### Backend & Database
- **Next.js API Routes** - Serverless API endpoints
- **MongoDB with Mongoose** - NoSQL database
- **NextAuth.js** - Authentication (OAuth + credentials)

### AI & Automation
- **Google Gemini AI** - Medication scanning and interaction checking
- **UiPath** - RPA workflow integration
- **Nodemailer** - Email notifications

### Development Tools
- **ESLint** - Code linting
- **tsx** - TypeScript execution

## 📊 Database Models

### User
- Roles: Patient, Family Member, Caregiver, Healthcare Provider, Administrator
- Authentication via email/password or Google OAuth
- Emergency contact information
- Date of birth for age-based dosing

### Medication
- Patient association
- Dosage, frequency, and schedule configuration
- Start/end dates
- Special instructions
- Inventory tracking
- Voice reminder support
- Pill description and photo verification

### MedicationLog
- Scheduled vs. actual taken times
- Status tracking: Taken, Skipped, Snoozed, Missed
- Snooze duration and skip reasons
- Location and pill photo verification
- Caregiver verification flags

### Alert
- Types: Missed Dose, Low Inventory, Emergency SOS, Dangerous Interaction, High Risk
- Real-time status tracking
- Caregiver resolution workflow

### CaregiverAssignment
- Patient-caregiver relationships
- Access levels: Read-Only, Full Access
- Unique assignment constraints

### WellnessCheck
- Patient wellness monitoring
- Caregiver check-in scheduling

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- MongoDB instance (local or cloud)
- Google Cloud Project with Gemini AI API key
- UiPath Studio/Orchestrator (for workflow integration)
- Email service credentials (SMTP)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd MedGuard/Med-Assist-AI
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment variables**
Create a `.env.local` file in the root:
```env
MONGODB_URI=mongodb://localhost:27017/medguard
NEXTAUTH_SECRET=your-secret-key
NEXTAUTH_URL=http://localhost:3000
GOOGLE_AI_API_KEY=your-gemini-api-key
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USER=your-email@example.com
EMAIL_PASSWORD=your-email-password
```

4. **Run the development server**
```bash
npm run dev
```

5. **Access the application**
Open [http://localhost:3000](http://localhost:3000) in your browser

## 🔌 UiPath Integration Setup

### API Endpoints for UiPath Workflows

MedGuard AI exposes REST API endpoints that UiPath bots can consume:

**Authentication**
- `POST /api/auth/register` - Register new users
- `POST /api/auth/login` - Authenticate users

**Medications**
- `GET /api/medications` - List patient medications
- `POST /api/medications` - Create medication schedule
- `PUT /api/medications/[id]` - Update medication details
- `DELETE /api/medications/[id]` - Remove medication

**Medication Logs**
- `GET /api/medication-logs` - Retrieve adherence history
- `POST /api/medication-logs` - Log medication intake
- `PUT /api/medication-logs/[id]` - Update log status

**Alerts**
- `GET /api/alerts` - List active alerts
- `POST /api/alerts` - Create new alert
- `PUT /api/alerts/[id]` - Resolve alert

**Caregivers**
- `GET /api/caregivers` - List assigned caregivers
- `POST /api/caregivers` - Assign caregiver to patient

**AI Services**
- `POST /api/ai/scanner` - Extract medication info from images
- `POST /api/ai/interaction` - Check drug interactions
- `POST /api/ai/chat` - AI health assistant

**Analytics**
- `GET /api/stats` - Patient adherence statistics

### Sample UiPath Workflow

```xml
<Sequence DisplayName="MedGuard Medication Sync">
  <HttpGet URL="https://your-domain.com/api/medications" 
           Headers="Authorization: Bearer {token}" 
           Response="medicationResponse" />
  
  <ForEach Items="medicationResponse.data" CurrentItem="medication">
    <Log Message="Processing: {medication.name}" />
    <!-- Process medication data and sync with EHR -->
  </ForEach>
</Sequence>
```

## 📁 Project Structure

```
MedGuard/
├── Med-Assist-AI/
│   ├── src/
│   │   ├── app/
│   │   │   ├── api/          # API routes
│   │   │   ├── dashboard/    # Main dashboard
│   │   │   ├── login/        # Authentication pages
│   │   │   ├── register/     # Registration pages
│   │   │   └── page.tsx      # Landing page
│   │   ├── components/      # React components
│   │   ├── lib/             # Utility functions
│   │   ├── models/          # MongoDB schemas
│   │   └── middleware.ts    # NextAuth middleware
│   ├── public/              # Static assets
│   └── package.json
└── README.md
```

## 🔐 Security Features

- Password hashing with bcryptjs
- JWT-based authentication via NextAuth
- Role-based access control (RBAC)
- API route protection
- Secure environment variable handling
- CORS configuration for UiPath integration

## 📈 Analytics & Reporting

The platform provides comprehensive analytics:
- Daily/weekly/monthly adherence rates
- Missed dose patterns and trends
- Caregiver response times
- Medication inventory forecasts
- Risk prediction scores

All analytics can be exported via API for UiPath workflows to generate custom reports.

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is proprietary software. All rights reserved.

## 🆘 Support

For technical support or UiPath integration assistance:
- Email: support@medguard.ai
- Documentation: [Internal Wiki]
- UiPath Integration Guide: [Separate Document]

## 🗺️ Roadmap

- [ ] Mobile app (iOS/Android)
- [ ] Advanced predictive ML models
- [ ] Direct EHR system integrations (Epic, Cerner)
- [ ] Voice-activated medication reminders
- [ ] Wearable device integration
- [ ] Multi-language support
- [ ] Telehealth integration
- [ ] Expanded UiPath workflow library

## 🌟 Acknowledgments

- Built with [Next.js](https://nextjs.org)
- UI components from [shadcn/ui](https://ui.shadcn.com)
- AI powered by [Google Gemini](https://ai.google.dev)
- RPA integration with [UiPath](https://uipath.com)
