## BlogApp

A blog application built with React and Appwrite, designed to provide a
practical end-to-end experience for creating and managing blog content.

> **Project status:** Update the feature list and configuration names
> below to match the current implementation before publishing.

## Overview

MegaBlog is a React-based blogging application that uses Appwrite for
backend services. The project brings together frontend development,
client-side routing, application state management, form handling, and
backend integration.

## Tech Stack

### Frontend

- **React 19** -- Component-based user interface
- **Vite** -- Development server and build tooling
- **React Router DOM** -- Client-side routing
- **Tailwind CSS 4** -- Utility-first styling

### State Management and Forms

- **Redux Toolkit** -- Application state management
- **React Redux** -- Connecting React components to the Redux store
- **React Hook Form** -- Form state and validation

### Backend and Integrations

- **Appwrite** -- Backend services, including authentication,
  database, and file storage
- **TinyMCE** -- Rich-text editor integration
- **html-react-parser** -- Parsing HTML content for rendering

## Features

The project is structured around the following application capabilities.
Keep only the items that are currently implemented in the repository:

- User authentication and session handling
- Protected routes for authenticated users
- Create and manage blog posts
- Rich-text content editing
- Upload and manage post images/files
- Display blog content
- Centralized application state using Redux Toolkit
- Form handling and validation

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (a current LTS version is
  recommended)
- npm (included with Node.js)
- An [Appwrite](https://appwrite.io/) project configured for the
  application

### 1. Clone the repository

```bash
git clone https://github.com/Akshayshetty11/MegaBlog_Project.git
cd MegaBlog_Project
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root and add the Appwrite/TinyMCE
configuration required by your source code.

For example, your project may use variables in this format:

```env
VITE_APPWRITE_URL=your_appwrite_endpoint
VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
VITE_APPWRITE_DATABASE_ID=your_database_id
VITE_APPWRITE_COLLECTION_ID=your_collection_id
VITE_APPWRITE_BUCKET_ID=your_storage_bucket_id
VITE_TINYMCE_API_KEY=your_tinymce_api_key
```

**Important:** These names are illustrative placeholders, not a verified
list of the variables read by the current source code. Check the
Appwrite configuration and editor setup in `src/` and use the exact
variable names expected there. Do not commit real API keys, secrets, or
private credentials. Ensure `.env` is excluded from version control.

### 4. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite in your terminal (typically
`http://localhost:5173`).

## Available Scripts

Command Description

---

`npm run dev` Starts the Vite development server
`npm run build` Creates a production build
`npm run preview` Previews the production build locally
`npm run lint` Runs ESLint

## Project Structure

The repository uses a Vite + React setup. The high-level structure is:

```text
MegaBlog_Project/
├── public/              # Static assets
├── src/                 # Application source code
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

The detailed `src/` structure can be documented here once the current
source folders and files are reviewed.

## Application Screenshots

Add screenshots of the main application screens here so visitors can
quickly understand the user interface.

```md
![MegaBlog application screenshot](./public/screenshots/homepage.png)
```

Place the screenshot at the referenced path, or update the path to match
the image you add.

## Build for Production

To create an optimized production build:

```bash
npm run build
```

The generated build output is created in the `dist/` directory by Vite.

## Author

**Akshay Shetty**

- GitHub: [@Akshayshetty11](https://github.com/Akshayshetty11)
- Project repository:
  [MegaBlog_Project](https://github.com/Akshayshetty11/MegaBlog_Project)

---

If you find this project useful, consider giving the repository a ⭐.
