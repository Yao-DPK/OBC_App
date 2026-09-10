## 📝 README – Partie 1/3 : Fonctionnement & Objectifs

Commençons par la première section. Je vais écrire en anglais (standard GitHub), mais je peux traduire en français si tu préfères.

---

```markdown
# 🏀 OBC – Sports Center Management Platform

> **A complete SaaS platform for managing a sports center with 200+ members** – registrations, events, payments, and multi-role management.

---

## 🎯 How It Works

OBC digitalizes the entire administrative and sports management of a basketball center. The platform replaces manual, paper-based processes with a **centralized, automated, and real-time system**.

### The Problem

Before OBC, the sports center managed **200+ members** using:
- ❌ Paper-based registration forms
- ❌ Scattered Excel files
- ❌ Manual payment tracking
- ❌ Lost documents and missing data
- ❌ No real-time visibility for administrators

### The Solution

OBC provides a **single platform** where:
- 🟢 **Members** register online in 3 steps
- 🟢 **Parents** track their children's registrations and payments
- 🟢 **Coaches** manage teams and events
- 🟢 **Admins** validate registrations, generate documents, and track payments in real time

### Key Objectives

| Objective | Description |
|-----------|-------------|
| **Centralize** | All member data in one secure place |
| **Automate** | The registration process end-to-end |
| **Track** | Payments, documents, and events in real time |
| **Secure** | Data with JWT authentication and role-based access |
| **Scale** | Handle 200+ members with room to grow |

### Workflow Overview

┌─────────────────────────────────────────────────────────────────┐
│                     MEMBER REGISTRATION FLOW                    │
└─────────────────────────────────────────────────────────────────┘

  [1] Pre-registration    →   [2] Validation    →   [3] Payment
      (Online form)           (Admin review)        
          │                        │                     │
          ▼                        ▼                     ▼
     Member creates          Admin validates       Member pays
     account & fills         documents &           online, receives
     personal info           approves              confirmation

  [4] Certificate         →   [5] Member Active
      (PDF generated)          (Full access)
          │                        │
          ▼                        ▼
     Admin generates         Member can access
     registration            dashboard, events,
     certificate             and payments
```

---

## ✨ Features

### 🌐 Landing Page

A public landing page presenting the sports center, its activities, and the registration process.

![Landing Page](.github/assets/obc_landing.png)

---

### 🔐 Authentication

Users can choose between:
- **Sign up** (new member)
- **Sign in** (existing member)
- **Forgot password** (password reset)

![Authentication Page](.github/assets/obc_home.png)

---

### 📝 Registration (3-Step Process)

A guided 3-step registration flow for new members.

#### Step 1 – Personal Information
Member fills in personal details (name, date of birth, contact, address). Also provide its caretakers infos

![Registration Step 1](.github/assets/obc_registration-step-1.png)

#### Step 2 – Signature
Member chooses its caretaker from the ones he provided previously with its signature.

![Registration Step 2](.github/assets/obc_registration-step-2.png)

#### Step 3 – Documents Upload
Member uploads required documents (ID, medical certificate, photo).

![Registration Step 3](.github/assets/obc_registration-step-3.png)



---

### 📊 Role-Based Dashboards

Each user role has a dedicated dashboard with adapted views and permissions.

#### 🛡️ Admin Dashboard
Full access to members, registrations, payments, events, and documents.

![Admin Dashboard](.github/assets/obc_admin1.png)

#### 👨‍👩‍👧 Parent Dashboard
Parents can track their children's registrations, payments, and event participation.

![Parent Dashboard](.github/assets/obc_parent.png)

#### 🏀 Player Dashboard
Players can view their profile, team, events, and payment status.

![Player Dashboard](.github/assets/obc_player.png)

---

### 🗂️ Registration Management (Admin)

Admins can manage all registrations in a centralized interface:
- Filter by status (pending, validated, rejected)
- Validate or reject registrations
- Generate certificates (PDF)
- Track payment status

![Registration Management](.github/assets/obc_admin_registration.png)

---


### 💳 Payment Management

- Subscription management
- Payment history
- Overdue payment alerts
- Automatic receipts

![Payment Management](.github/assets/obc_admin_payments.png)

---


## 🛠️ Technologies

### Frontend

| Technology | Purpose |
|------------|---------|
| **React 18** | UI library |
| **Next.js 14** | React framework (App Router) |
| **TypeScript** | Type safety |
| **Tailwind CSS** | Styling |
| **Shadcn/ui** | UI components |
| **Zustand** | State management |
| **Framer Motion** | Animations |

### Backend

| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime |
| **NestJS** | Backend framework |
| **TypeScript** | Type safety |
| **PostgreSQL** | Main database |
| **Drizzle ORM** | Type-safe ORM |
| **JWT + bcrypt** | Authentication |
| **Stripe API** | Payments |

### DevOps & Cloud

| Technology | Purpose |
|------------|---------|
| **Docker** | Containerization |
| **Kubernetes** | Orchestration (EKS/GKE/AKS) |
| **Terraform** | Infrastructure as Code |
| **AWS / GCP / Azure** | Multi-cloud deployment |
| **GitHub Actions** | CI/CD pipelines |

### Monitoring & Messaging

| Technology | Purpose |
|------------|---------|
| **Prometheus** | Metrics collection |
| **Grafana** | Dashboards & alerting |
| **RabbitMQ** | Async messaging |
| **MongoDB** | Logs & analytics |

---

## 🔗 Links

| Resource | Link |
|----------|------|
| 🌐 **Live App** | [https://app.olympicbasket.com](https://app.olympicbasket.com) |


---

## 👤 Author

**Yao KONAN**  
*Software Engineer Full-Stack TypeScript (React/Node) & IA*

- 🌐 Portfolio: [yaokonan.vercel.app](https://yaokonan.vercel.app/)
- 💼 LinkedIn: [linkedin.com/in/yaokonan](https://www.linkedin.com/in/yaokonan/)
- 🐙 GitHub: [github.com/yaokonan](https://github.com/yaokonan)
- 📧 Email: [yao.konan2709@gmail.com](mailto:yao.konan2709@gmail.com)

---

## 📄 License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **NestJS** community for the amazing framework
- **Next.js** team for the App Router
- **Drizzle** for the type-safe ORM
- **Stripe** for the payment infrastructure
- All contributors and testers

---

<div align="center">

**⭐ If you find this project useful, please give it a star! ⭐**

Made with ❤️ by [Yao KONAN](https://github.com/yaokonan)

</div>
