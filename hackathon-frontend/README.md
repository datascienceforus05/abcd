# 🚀 InnoVault 2024 - IIT Bhilai Hackathon

Official frontend website for the **InnoVault 2024** hackathon organized by Indian Institute of Technology Bhilai.

## 📋 Overview

**InnoVault 2024** is a national-level online hackathon featuring:
- **48 Hours** of innovation and coding
- **₹23,000** Prize Pool
- **15+** Technology Tracks
- **500+** Expected Participants

## 🏆 Prize Distribution

| Position | Prize Amount |
|----------|-------------|
| 🥇 Winner | ₹10,000 |
| 🥈 2nd Runner Up | ₹8,000 |
| 🥉 3rd Runner Up | ₹5,000 |

Additional prizes include certificates, internship opportunities, and special mentions.

## 📅 Important Dates

- **Registration Opens**: February 20, 2024
- **Problem Statements Released**: March 1, 2024
- **Submission Deadline**: March 5, 2024 - 11:59 PM
- **Evaluation Period**: March 8-10, 2024
- **Results Announcement**: March 15, 2024

## 🎯 Hackathon Tracks

1. Artificial Intelligence & Machine Learning
2. Web & Mobile Development
3. Cybersecurity
4. Sustainability & Green Tech
5. Healthcare Technology
6. Fintech & Blockchain
7. IoT & Robotics
8. Gaming & VR/AR

## 🛠️ Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom styling with animations
- **JavaScript (ES6+)** - Interactive functionality
- **Font Awesome** - Icons
- **Google Fonts** - Typography (Poppins & Orbitron)

## 📁 Project Structure

```
hackathon-frontend/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # Complete stylesheet
├── js/
│   └── main.js         # JavaScript functionality
├── images/
│   └── iit-bhilai-logo.svg  # Logo placeholder
└── README.md           # This file
```

## ✨ Features

- 🌟 Animated starry background
- 📱 Fully responsive design
- ⏱️ Live countdown timer
- 🎨 Modern gradient UI
- 📜 Smooth scroll navigation
- ❓ Interactive FAQ section
- 🏆 Animated prize podium
- 📊 Statistics counter animation
- 🎯 Registration modal with Google Form integration
- 🌙 Dark theme optimized

## 🚀 Getting Started

### Option 1: Direct Open
Simply open `index.html` in your web browser.

### Option 2: Local Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000`

## 🔗 Setting Up Registration

To add your Google Form link:

1. Create a Google Form for registration
2. Copy the form URL
3. In `index.html`, find the line:
   ```html
   <a href="https://forms.google.com/your-form-link" target="_blank" class="btn-register" id="googleFormLink">
   ```
4. Replace `https://forms.google.com/your-form-link` with your actual Google Form URL

Alternatively, use the JavaScript function:
```javascript
setGoogleFormLink('YOUR_GOOGLE_FORM_URL');
```

## 🎨 Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
    /* ... more variables */
}
```

### Content
All content can be modified directly in `index.html`.

### Logo
Replace `images/iit-bhilai-logo.svg` with the official IIT Bhilai logo.

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 🤝 Contributing

This is an official project for IIT Bhilai. For modifications, please contact the development team.

## 📞 Contact

- **Email**: hackathon@iitbhilai.ac.in
- **Website**: https://www.iitbhilai.ac.in

## 📄 License

© 2024 InnoVault - IIT Bhilai. All rights reserved.

---

Made with ❤️ by Team InnoVault
