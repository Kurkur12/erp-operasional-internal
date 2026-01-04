# Operational ERP with AI Insight

> Enterprise Resource Planning system with AI-powered operational intelligence using Groq API

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=flat&logo=laravel)](https://laravel.com)
[![Filament](https://img.shields.io/badge/Filament-3.x-FFAA00?style=flat&logo=filament)](https://filamentphp.com)
[![Groq](https://img.shields.io/badge/Groq-AI-00A67E?style=flat)](https://groq.com)

---

## 📌 Project Overview

**Operational ERP with AI Insight** is an internal enterprise resource planning system designed to streamline operational activities, measure performance against SLAs and KPIs, detect operational risks early, and deliver AI-generated insights for management decision-making.

### 🎯 Business Outcome

Enable management to make **data-driven decisions quickly** rather than relying on intuition, through automated analysis and AI-powered narrative insights.

---

## 🚀 Key Features

### ✨ Core Capabilities

- **Task & Activity Management** - Track workload, productivity, and deadlines
- **Incident & Issue Tracking** - Monitor operational disruptions with severity classification
- **SLA & KPI Configuration** - Flexible threshold management per role/team
- **AI Insight Engine** - Automated narrative generation from operational data
- **Real-time Dashboards** - Role-based visibility with KPI cards and trend charts
- **Audit Trail** - Complete traceability of user activities and system insights

---

## 👥 Target Users & Roles

| Role | Description | Access Level |
|------|-------------|--------------|
| **Staff** | Input tasks, reports, and incidents | Create & Update |
| **Supervisor** | Monitor team performance and validate activities | Read & Validate |
| **Manager** | Access insights, KPIs, and risk analysis | Read-only Insights |
| **Admin** | Configure system settings, SLAs, and user access | Full Access |

> **Note:** This system is designed for internal use only—no public user access.

---

## 🏗️ System Architecture

### Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Laravel 11.x |
| **Admin UI** | Filament 3.x |
| **Queue** | Redis |
| **Database** | MySQL |
| **AI Engine** | Groq API |
| **Authentication** | Laravel Sanctum |

### System Flow

```mermaid
graph TD
    A[User Input] --> B[Task/Incident Management]
    B --> C[Data Aggregation]
    C --> D[SLA/KPI Analysis]
    D --> E[Risk Scoring]
    E --> F[AI Narrative Generation]
    F --> G[Insight Persistence]
    G --> H[Dashboard Display]
    H --> I[Management Decision]
```

---

## 📦 Modules

### 🔐 Module 1: User & Access Management

**Purpose:** Enterprise-grade access control

**Features:**
- Role-based access control (RBAC)
- Policy enforcement
- Audit log for user activities
- Secure authentication

**Acceptance Criteria:**
- ✅ Staff cannot view insights
- ✅ Manager has read-only access to insights
- ✅ Admin has full system access

---

### 📋 Module 2: Task & Activity Management

**Purpose:** Track workload and productivity

**Features:**
- CRUD operations for tasks
- User assignment
- Estimated vs. actual time tracking
- Status & priority management
- Deadline monitoring

**Business Rules:**
- Overdue tasks are auto-flagged
- Workload exceeding SLA limits triggers alerts

---

### 🚨 Module 3: Incident & Issue Tracking

**Purpose:** Record and analyze operational disruptions

**Features:**
- Severity levels: Low, Medium, High, Critical
- Categories: System, Human, External
- Root cause tagging
- Auto-calculated resolution time
- Incident trend analysis

**Business Rules:**
- Critical incidents trigger automatic alerts
- Repeated root causes are flagged as high risk

---

### ⚙️ Module 4: SLA & KPI Configuration

**Purpose:** Flexible performance measurement

**Features:**
- Define SLA thresholds
- Configure KPI weights
- Enable/disable rules dynamically
- Role/team-specific thresholds

**Example SLAs:**
- Task overdue rate ≤ 10%
- Critical incidents ≤ 2 per week

---

### 📊 Module 5: Reporting & Metric Aggregation

**Purpose:** Transform data into actionable metrics

**Calculated Metrics:**
- SLA breach rate
- Average tasks per user
- Incident frequency
- Resolution time
- Workload imbalance

**Output:**
- Structured metric JSON
- Period-based snapshots

---

### 🤖 Module 6: AI Insight Engine (Core Value)

**Purpose:** Translate data into business language

**Processing Layers:**
1. Data aggregation
2. Rule-based analysis
3. Risk scoring
4. AI narrative generation (Groq)
5. Insight persistence

**Insight Output:**
- Executive summary
- Risk level assessment
- Recommended actions
- Generation timestamp

> **Note:** Insights are scheduled, not real-time

---

### 📈 Module 7: Filament Dashboard

**Purpose:** Fast, clear operational visibility

#### Manager Dashboard
- KPI cards
- Risk indicators
- AI Insight display
- Trend charts

#### Supervisor Dashboard
- Team workload overview
- At-risk tasks
- Incident heatmap

---

### 🔍 Module 8: Insight Traceability & Failsafe

**Purpose:** Enterprise readiness and reliability

**Features:**
- Insight history log
- Metric snapshots per insight
- Manual insight regeneration
- Fallback insights when AI fails

---

## 🎯 Scope Definition

### ✅ In Scope

- Task & incident management
- SLA-based analysis
- AI narrative insights
- Internal dashboards

### ❌ Out of Scope

- Accounting/Finance modules
- Payroll management
- External API integrations
- Native mobile applications

---

## 🔒 Security & Compliance

- ✅ Role-based policy enforcement
- ✅ Input validation and sanitization
- ✅ No raw data sent to AI (processed metrics only)
- ✅ Complete audit trail
- ✅ Secure API key handling

---

## 📋 Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| **Dashboard Response Time** | < 500ms |
| **AI Insight Caching** | Enabled |
| **Error Handling** | Comprehensive logging |
| **Code Quality** | Maintainable structure |
| **API Security** | Encrypted key storage |

---

## 🚢 Delivery Plan (MVP)

**Target Timeline:** 14 days

### Milestones

1. ✅ Core module development
2. ✅ AI insight engine integration
3. ✅ Dashboard implementation
4. ✅ Portfolio-ready documentation

---

## 📊 Success Metrics

| Metric | Definition |
|--------|------------|
| **Automated Insights** | Insights generated without manual triggers |
| **SLA Detection** | Breach detection accuracy |
| **Insight Clarity** | Understandable by non-technical users |
| **System Resilience** | Usable even when AI is unavailable |

---

## ⚠️ Risks & Mitigation

| Risk | Mitigation Strategy |
|------|---------------------|
| **Scope Creep** | Strict MVP adherence |
| **AI Hallucination** | Rule-based data validation |
| **API Failure** | Fallback logic implementation |
| **Overengineering** | Use Filament defaults |

---

## 🛠️ Installation

### Prerequisites

- PHP 8.2+
- Composer
- MySQL 8.0+
- Redis
- Node.js & NPM

### Setup Steps

```bash
# Clone repository
git clone <repository-url>
cd erp-operasional-internal

# Install dependencies
composer install
npm install

# Environment configuration
cp .env.example .env
php artisan key:generate

# Database setup
php artisan migrate --seed

# Build assets
npm run build

# Start queue worker
php artisan queue:work

# Serve application
php artisan serve
```

### Environment Variables

```env
# Groq AI Configuration
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=mixtral-8x7b-32768

# Redis Configuration
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```

---

## 📖 Usage

### Default Admin Access

```
Email: admin@example.com
Password: password
```

> **Important:** Change default credentials immediately after first login.

### Generating AI Insights

```bash
# Manual insight generation
php artisan insights:generate

# Scheduled generation (configured in app/Console/Kernel.php)
php artisan schedule:work
```

---

## 🤝 Contributing

This is an internal project. For contribution guidelines, please contact the development team.

---

## 📄 License

Proprietary - Internal Use Only

---

## 📞 Support

For technical support or questions, contact:
- **Development Team:** [Your Team Email]
- **Project Manager:** [PM Email]

---

## 🎯 Project Status

**Current Phase:** MVP Development  
**Target Completion:** [Insert Date]  
**Last Updated:** January 2026

---

<div align="center">

**Built with ❤️ for operational excellence**

</div>
