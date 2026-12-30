# Weaverleaders

> A mobile-friendly web application for booking and managing appointments, with a dedicated admin panel. Built as a client project.

## ✨ Features

### 👤 User
- Sign up and log in securely
- Apply for appointments online
- Use the site comfortably on mobile, tablet and desktop

### 🛡️ Admin Panel
- View registered users and their login details
- View all appointment applications
- Download appointment details as a PDF

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Firebase (Cloud Firestore) |
| Authentication | Firebase Authentication |
| Hosting | Vercel |
| Domain | GoDaddy |

## 🔄 How It Works

1. A user creates an account or logs in.
2. The user submits an appointment application.
3. The details are saved in Cloud Firestore.
4. The admin reviews applications in the admin panel.
5. The admin downloads the details as a PDF.

## 🚀 Getting Started

### Prerequisites
- A Firebase project with Authentication and Firestore enabled
- A local web server, such as the VS Code Live Server extension

### Installation

```bash
git clone https://github.com/nihalproject70-art/<repository-name>.git
cd <repository-name>
```

1. Copy your web app config from the Firebase console into the project's Firebase config file.
2. Open the project with your local server.

## 🌐 Deployment on Vercel

1. Push the code to GitHub.
2. In Vercel, import the repository as a new project.
3. For a plain HTML, CSS and JS site, choose the **Other** preset with no build command.
4. Deploy.
5. In Firebase, add your Vercel domain under **Authentication → Settings → Authorized domains**.

## 🔗 Custom Domain (GoDaddy)

1. In Vercel, open **Settings → Domains** and add the domain, both with and without `www`.
2. In GoDaddy, open the domain's **DNS** settings.
3. Add an `A` record for `@` and a `CNAME` record for `www`, using the values Vercel shows.
4. Remove old or conflicting records for `@` and `www`, and keep the email (`MX`, `TXT`) records.
5. In Firebase, add both domains under **Authentication → Settings → Authorized domains**.

## 🔐 Security

- Only admin accounts should be able to read all users and appointments.
- Regular users should be able to access only their own data.
- Enforce both rules in **Firestore Security Rules**. Hiding the admin page is not enough.
- Never commit service account keys or passwords.

## 👨‍💻 Developer

**Niyal Ahmed N**
GitHub: [@nihalproject70-art](https://github.com/nihalproject70-art)

## 📄 License

Developed for a client. Usage and ownership follow the project agreement.
