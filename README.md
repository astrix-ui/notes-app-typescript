# TypeScript Note App

A modern, responsive note-taking application built with React, TypeScript, and Bootstrap. This app allows users to create, edit, organize, and search through notes with a tagging system, all stored locally in the browser.

## 🚀 Features

- **Create & Edit Notes**: Write notes with markdown support and rich text formatting
- **Tag Management**: Organize notes with custom tags for easy categorization
- **Search & Filter**: Find notes quickly by title or filter by tags
- **Local Storage**: All data persists in browser's local storage - no server required
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Tag Editor**: Bulk edit and manage all your tags in one place
- **Intuitive Navigation**: Clean, user-friendly interface with smooth transitions

## 🛠️ Tech Stack

### Frontend Framework
- **React 19.1.1** - Modern React with latest features
- **TypeScript 5.8.3** - Type-safe JavaScript for better development experience
- **React Router DOM 6.16.0** - Client-side routing for single-page application

### UI & Styling
- **Bootstrap 5.3.8** - Responsive CSS framework
- **React Bootstrap 2.10.10** - Bootstrap components for React
- **CSS Modules** - Scoped styling for components

### Form & Input Handling
- **React Select 5.10.2** - Advanced select components with multi-select support
- **React Select Creatable** - Create new tags on-the-fly

### Utilities
- **UUID 12.0.0** - Generate unique identifiers for notes and tags
- **React Markdown 10.1.0** - Render markdown content (ready for future implementation)

### Development Tools
- **Vite 7.1.2** - Fast build tool and development server
- **ESLint** - Code linting and formatting
- **TypeScript ESLint** - TypeScript-specific linting rules

## 📁 Project Structure

```
src/
├── App.tsx              # Main application component with routing
├── main.tsx             # Application entry point
├── useLocalStorage.ts   # Custom hook for localStorage persistence
├── NoteList.tsx         # Notes listing and search functionality
├── NewNote.tsx          # Create new note page
├── EditNote.tsx         # Edit existing note page
├── Note.tsx             # Individual note display
├── NoteForm.tsx         # Reusable form component for note creation/editing
├── NoteLayout.tsx       # Layout wrapper for note-related pages
├── NotesList.module.css # Styles for note cards and animations
└── assets/              # Static assets
```

## 🏃‍♂️ Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd typescript-note-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to view the application

### Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build the app for production
- `npm run preview` - Preview the production build locally

## 💡 How It Works

### Data Management
The application uses a custom `useLocalStorage` hook to persist data in the browser's localStorage. This means:
- No server setup required
- Data persists between browser sessions
- Works offline
- Each user's data stays on their device

### Note Structure
Each note contains:
- **ID**: Unique identifier (UUID)
- **Title**: Note title for easy identification
- **Markdown**: Note content (supports plain text, ready for markdown rendering)
- **Tags**: Array of associated tags for organization

### Tag System
- Create tags on-the-fly while writing notes
- Filter notes by multiple tags simultaneously
- Edit tag names globally (updates all associated notes)
- Delete unused tags

### Routing
The app uses React Router for navigation:
- `/` - Home page with note list and search
- `/new` - Create a new note
- `/:id` - View a specific note
- `/:id/edit` - Edit a specific note

## 🎨 User Interface

### Home Page
- Grid layout of note cards
- Search by title functionality
- Multi-tag filtering
- Quick access to create new notes
- Tag management modal

### Note Cards
- Hover effects with smooth animations
- Display note title and associated tags
- Click to view full note

### Note Editor
- Clean, distraction-free writing interface
- Tag selection with autocomplete
- Create new tags inline
- Save/Cancel actions

## 🔧 Customization

### Styling
The app uses Bootstrap for base styling with custom CSS modules for specific components. You can customize:
- Colors and themes by modifying Bootstrap variables
- Card animations in `NotesList.module.css`
- Layout and spacing through Bootstrap classes

### Features
The codebase is structured to easily add new features:
- Markdown rendering (react-markdown is already included)
- Export/import functionality
- Note categories beyond tags
- Rich text editing

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

This creates a `dist` folder with optimized static files that can be deployed to any static hosting service like:
- Netlify
- Vercel
- GitHub Pages
- AWS S3
- Any web server

### Environment Configuration
The app is configured as a Single Page Application (SPA) and includes fallback routing for production deployment.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🔮 Future Enhancements

- [ ] Markdown preview and rendering
- [ ] Note export (PDF, Markdown files)
- [ ] Import notes from files
- [ ] Dark/light theme toggle
- [ ] Note sharing capabilities
- [ ] Rich text editor integration
- [ ] Note templates
- [ ] Backup and sync options

---

Built with ❤️ using React, TypeScript, and modern web technologies.