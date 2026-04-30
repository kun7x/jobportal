# Complete Frontend File Summaries

## Configuration
- `.eslintrc.cjs`: ESLint configuration for code quality
- `.gitignore`: Specifies files to exclude from version control
- `components.json`: UI components configuration
- `jsconfig.json`: JavaScript project configuration
- `package.json`: Defines project dependencies and scripts
- `package-lock.json`: Locks dependency versions
- `postcss.config.js`: PostCSS configuration for CSS processing
- `tailwind.config.js`: Tailwind CSS utility configuration
- `vite.config.js`: Vite build tool configuration
- `README.md`: Project documentation

## Core Files
- `index.html`: Main HTML entry point
- `main.jsx`: Renders the React application root
- `App.jsx`: Root React component
- `App.css`: Global application styles
- `index.css`: Base stylesheet

## Public Assets
- `public/vite.svg`: Application logo asset

## Components
### Main Components
- `AppliedJobTable.jsx`: Displays user's applied jobs in table format
- `Browse.jsx`: Job browsing interface component
- `CategoryCarousel.jsx`: Interactive job category carousel
- `FilterCard.jsx`: Job filtering interface component
- `HeroSection.jsx`: Landing page hero banner
- `Home.jsx`: Main home page component
- `Job.jsx`: Individual job listing card
- `JobDescription.jsx`: Detailed job view component
- `Jobs.jsx`: Main jobs listing page
- `LatestJobCards.jsx`: Recent jobs display cards
- `LatestJobs.jsx`: Recent jobs section component
- `Profile.jsx`: User profile management
- `UpdateProfileDialog.jsx`: Profile editing modal

### Admin Components
- `AdminJobs.jsx`: Admin job management dashboard
- `AdminJobsTable.jsx`: Interactive jobs table for admins
- `Applicants.jsx`: Applicant management interface
- `ApplicantsTable.jsx`: Structured applicants data table
- `Companies.jsx`: Company management dashboard
- `CompaniesTable.jsx`: Companies data table
- `CompanyCreate.jsx`: Company creation form
- `CompanySetup.jsx`: Company setup wizard
- `PostJob.jsx`: Job posting form
- `ProtectedRoute.jsx`: Route protection for admin pages

### Auth Components
- `Login.jsx`: User login form
- `Signup.jsx`: User registration form

### Shared Components
- `Footer.jsx`: Application footer
- `Navbar.jsx`: Main navigation bar

### UI Components
- `avatar.jsx`: User avatar component
- `badge.jsx`: Status badge component
- `button.jsx`: Custom button component
- `carousel.jsx`: Image/content carousel
- `dialog.jsx`: Modal dialog component
- `input.jsx`: Form input component
- `label.jsx`: Form label component
- `popover.jsx`: Popover/tooltip component
- `radio-group.jsx`: Radio button group
- `select.jsx`: Custom select dropdown
- `sonner.jsx`: Notification component
- `table.jsx`: Data table component

## Hooks
- `useGetAllAdminJobs.jsx`: Fetches admin job data
- `useGetAllCompanies.jsx`: Fetches company data
- `useGetAllJobs.jsx`: Fetches job listings
- `useGetAppliedJobs.jsx`: Fetches user's applied jobs
- `useGetCompanyById.jsx`: Fetches specific company data

## State Management
- `applicationSlice.js`: Manages application state
- `authSlice.js`: Handles authentication state
- `companySlice.js`: Manages company-related state
- `jobSlice.js`: Handles job-related state
- `store.js`: Redux store configuration

## Utilities
- `constant.js`: Application constants and config
- `utils.js`: Shared utility functions
