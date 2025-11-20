# 📅 Photo Calendar App

A beautiful, fully-featured photo calendar application built with React. Create personalized calendars with photos and track important events like birthdays, anniversaries, and more!

![Photo Calendar](https://img.shields.io/badge/React-18.x-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## ✨ Features

### 📸 Photo Management
- Upload custom photos for each month (JPEG, PNG, GIF, WebP)
- Image validation (max 5MB)
- Easy remove/replace functionality
- Beautiful placeholder for months without photos

### 📆 Event Tracking
- Add unlimited events per month
- Three event types:
  - 🎂 **Birthday** (Pink indicator)
  - ❤️ **Anniversary** (Red indicator)
  - 📅 **Other Events** (Blue indicator)
- Visual event indicators on calendar dates
- Event list with easy management

### 💾 Data Management
- **Auto-save**: All data automatically saved to localStorage
- **Export/Backup**: Download your calendar data as JSON
- **Import**: Restore from backup files
- **Year Navigation**: Easily switch between years
- **Clear Data**: Option to reset calendar with confirmation

### 🖨️ Export Options
- **Print**: Print-optimized landscape layout
- **Download**: Save calendar as high-quality PNG image
- Print-friendly with automatic 3-column grid

### 📱 Fully Responsive
- **Mobile**: Single column layout (< 640px)
- **Tablet**: 2 columns (640px - 1024px)
- **Desktop**: 3 columns (1024px - 1280px)
- **Large Desktop**: 4 columns (> 1280px)

### 🎨 UI/UX Features
- Current month highlighted with blue ring
- Today's date highlighted in blue
- Smooth hover effects and transitions
- Loading states and error handling
- Form validation with helpful error messages
- Responsive modal dialogs
- Clean, modern design with Tailwind CSS

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/photo-calendar.git
cd photo-calendar
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
```

3. **Required dependencies**
```bash
npm install react react-dom lucide-react
```

### Running the App

```bash
npm start
# or
yarn start
```

Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## 📦 Build for Production

```bash
npm run build
# or
yarn build
```

This creates an optimized production build in the `build` folder.

## 🎯 Usage Guide

### Adding Photos
1. Click the camera icon on any month card
2. Select an image file (max 5MB)
3. Photo will be automatically saved
4. Click the X button to remove a photo

### Adding Events
1. Click "Add Event" button on any month
2. Fill in the details:
   - **Date**: Day of the month (1-31)
   - **Title**: Event name (2-50 characters)
   - **Type**: Birthday, Anniversary, or Other
3. Click "Add Event" to save
4. Events appear in the list below the calendar

### Managing Data
- **Export**: Click "Backup" to download JSON file
- **Import**: Click "Import" to restore from backup
- **Clear**: Click "Clear" to delete all data for current year
- **Navigate Years**: Use arrows or input field to change year

### Printing/Downloading
- **Print**: Click "Print" for print-optimized view
- **Download**: Click "Download" to save as PNG image

## 🛠️ Technical Details

### Technologies Used
- **React** 18.x - UI framework
- **Lucide React** - Icon library
- **Tailwind CSS** - Styling (via utility classes)
- **html2canvas** - Canvas rendering for downloads
- **localStorage** - Data persistence

### Key Components
- `PhotoCalendar` - Main component
- `MonthCard` - Individual month display
- Event management modals
- Responsive grid layout

### Data Structure
```javascript
{
  "0": { // January (0-indexed)
    "image": "base64_image_data",
    "imageName": "photo.jpg",
    "uploadDate": "2025-01-01T00:00:00.000Z",
    "events": [
      {
        "id": 1234567890,
        "date": 15,
        "title": "Birthday Party",
        "type": "birthday",
        "createdAt": "2025-01-01T00:00:00.000Z"
      }
    ]
  }
}
```

### Storage
- Data stored in localStorage as `calendar-{year}`
- Separate storage for each year
- Automatic save on every change

## 🎨 Customization

### Colors
Edit the Tailwind classes in the component:
- Primary: `bg-blue-500` (buttons, highlights)
- Birthday: `bg-pink-500`
- Anniversary: `bg-red-500`
- Other events: `bg-blue-500`

### Layout
Adjust grid columns in the main div:
```jsx
className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4"
```

## 🐛 Troubleshooting

### Images not loading
- Check file size (max 5MB)
- Ensure file type is supported (JPEG, PNG, GIF, WebP)

### Data not saving
- Check browser localStorage is enabled
- Clear cache if storage is full
- Try exporting and reimporting data

### Print layout issues
- Use landscape orientation
- Check browser print settings
- Ensure CSS is loaded

## 📝 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📧 Support

For support, email your-email@example.com or open an issue on GitHub.

## 🙏 Acknowledgments

- Icons by [Lucide](https://lucide.dev/)
- Built with [React](https://reactjs.org/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)

---

Made with ❤️ by Kuldeep Kumawat