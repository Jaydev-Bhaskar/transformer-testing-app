# Transformer Testing App

This is a generic version of the Transformer Testing application. It has been built so that it can be easily configured and deployed for any transformer manufacturing company.

## Customization

To rebrand this application for a new company, follow these two steps:

### 1. Update Environment Variables

You need to update the environment variables in both the Admin Panel and the Backend.

**Admin Panel (`Admin Panel Design latest/.env`):**
```
VITE_COMPANY_NAME="Your Company Name"
VITE_COMPANY_SHORT_NAME="Your Short Name"
```

**Backend (`Backend/.env`):**
```
COMPANY_NAME="Your Company Name"
COMPANY_SHORT_NAME="Your Short Name"
```

### 2. Update the Logo

Replace the default company logo in the assets folder:
`Admin Panel Design latest/src/assets/logo.jpg`.

(Simply save your new logo as a `.jpg` with the name `logo.jpg` to avoid any code changes).

## Running the Application

### Frontend
```bash
cd "Admin Panel Design latest"
npm install
npm run dev
```

### Backend
```bash
cd Backend
npm install
npm start
```
