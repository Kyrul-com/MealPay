# 🍽️ School Meal Payment System

A modern, full-featured static web application for managing school meal payments with role-based dashboards for administrators, parents, and business vendors.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 📋 Table of Contents

- [Features](#-features)
- [Demo Credentials](#-demo-credentials)
- [Installation](#-installation)
- [File Structure](#-file-structure)
- [User Roles](#-user-roles)
- [Technology Stack](#-technology-stack)
- [Design Features](#-design-features)
- [Browser Support](#-browser-support)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🔐 Authentication System
- Role-based login (Admin, Parent, Business)
- Session management using sessionStorage
- Automatic role-based redirection
- Secure logout functionality

### 👨‍💼 Admin Dashboard
- **Vendor Management**
  - View all registered business vendors
  - Add new vendors with contact details
  - Activate/deactivate vendor accounts
  - Monitor vendor performance metrics
  - View detailed vendor analytics
- **Parent Management**
  - Comprehensive parent directory
  - Real-time search functionality
  - Filter by status (Active, Low Balance, High Spending)
  - View parent account details and balances
  - Monitor spending patterns
- **System Activity**
  - Real-time activity feed
  - Track all transactions and system events
  - Color-coded activity types
- **Reporting System**
  - Daily revenue reports
  - Parent activity reports
  - Vendor performance analytics
  - Student balance reports

### 👨‍👩‍👧 Parent Dashboard
- **Account Overview**
  - View total balance across all children
  - Track weekly and monthly spending
  - Monitor meal count statistics
- **Top-up System**
  - Quick preset amounts ($10, $25, $50, $100)
  - Custom amount input
  - Individual or bulk child top-ups
  - Instant balance updates
- **Transaction History**
  - Complete transaction log
  - Filter by child
  - View purchases and top-ups
  - Date and time stamps
- **Child Management**
  - View all registered children
  - Individual balance tracking
  - Quick top-up buttons per child

### 🏪 Business Dashboard
- **Menu Management**
  - Add new menu items with pricing
  - Categorize items (Main, Side, Drink, Dessert, Combo)
  - Remove items from menu
  - Track item sales statistics
- **Cashier System (POS)**
  - Interactive menu selection
  - Real-time order building
  - Quantity controls
  - Order summary with totals
  - Card tap simulation
- **Sales Analytics**
  - Real-time revenue tracking
  - Today's and monthly sales
  - Order count statistics
  - Top selling items
  - Customer ratings
- **Payment Processing**
  - Simulated card tap interface
  - Automatic revenue updates
  - Transaction confirmation

## 🔑 Demo Credentials

```
Username: user
Password: 1234
Roles: admin | parent | business
```

## 🚀 Installation

### Quick Start

1. **Clone or download the repository**
   ```bash
   git clone https://github.com/yourusername/school-meal-payment.git
   cd school-meal-payment
   ```

2. **File structure should look like this:**
   ```
   school-meal-payment/
   ├── index.html
   ├── admin_dashboard.html
   ├── parent_dashboard.html
   ├── business_dashboard.html
   ├── style.css
   └── README.md
   ```

3. **Open `index.html` in your browser**
   ```bash
   # Using Python (Python 3)
   python -m http.server 8000
   
   # Using PHP
   php -S localhost:8000
   
   # Or simply open the file
   open index.html  # macOS
   start index.html # Windows
   xdg-open index.html # Linux
   ```

4. **Access the application**
   - Navigate to `http://localhost:8000` (if using server)
   - Or open `index.html` directly in your browser

### No Installation Required!
This is a pure static website with no dependencies or build process. Just open `index.html` and start using it!

## 📁 File Structure

```
school-meal-payment/
│
├── index.html                 # Login page with authentication
├── admin_dashboard.html       # Admin control panel
├── parent_dashboard.html      # Parent account management
├── business_dashboard.html    # Vendor POS and menu management
├── style.css                  # Complete styling and animations
└── README.md                  # This file
```

### File Descriptions

- **index.html**: Entry point with login form, role selection, and authentication logic
- **admin_dashboard.html**: Complete admin interface with vendor/parent management and reports
- **parent_dashboard.html**: Parent portal with top-up system and transaction history
- **business_dashboard.html**: Vendor dashboard with cashier system and menu management
- **style.css**: All styles including animations, responsive design, and theme

## 👥 User Roles

### 🛡️ Administrator
**Primary Functions:**
- Oversee entire system
- Manage business vendors
- Monitor parent accounts
- Generate reports
- View system activity

**Access Level:** Full system access

### 👨‍👩‍👧 Parent
**Primary Functions:**
- View child accounts
- Add funds to accounts
- Monitor spending
- Track transactions
- Manage meal preferences

**Access Level:** Own family data only

### 🏪 Business Vendor
**Primary Functions:**
- Process meal payments
- Manage menu items
- Track sales statistics
- Monitor revenue
- View customer orders

**Access Level:** Own business data only

## 🛠️ Technology Stack

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with animations
- **Vanilla JavaScript** - No frameworks or libraries

### Design
- **Google Fonts** - Poppins & Space Grotesk
- **CSS Grid & Flexbox** - Responsive layouts
- **CSS Animations** - Smooth transitions and effects

### Storage
- **sessionStorage** - Client-side session management
- **In-memory data** - Demo data stored in JavaScript

### Architecture
- **Pure Static** - No backend required
- **Single Page Components** - Modular dashboard design
- **Role-based Routing** - JavaScript-based navigation

## 🎨 Design Features

### Theme
- **osu! Inspired Design**
- **Dark Mode** - Easy on the eyes
- **Pink Accent Color** (#ff6699)
- **Modern & Clean** - Minimalist interface

### Animations
- ✨ Floating triangle background
- 🎭 Smooth page transitions
- 🌊 Hover effects on all interactive elements
- 📊 Staggered card animations
- 💫 Modal slide-ins
- 🎯 Button ripple effects

### Responsive Design
- 📱 Mobile-first approach
- 💻 Tablet optimized
- 🖥️ Desktop enhanced
- 📐 Flexible grid layouts
- 🔄 Adaptive components

### Typography
- **Headings**: Space Grotesk (Bold, Geometric)
- **Body**: Poppins (Clean, Modern)
- **Code**: Monospace for demo credentials

## 🌐 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 90+ | ✅ Fully Supported |
| Firefox | 88+ | ✅ Fully Supported |
| Safari | 14+ | ✅ Fully Supported |
| Edge | 90+ | ✅ Fully Supported |
| Opera | 76+ | ✅ Fully Supported |

### Requirements
- Modern browser with ES6 support
- JavaScript enabled
- sessionStorage support
- CSS Grid & Flexbox support

## 📸 Screenshots

### Login Page
![Login Page](https://via.placeholder.com/800x500/0a0a15/ff6699?text=Login+Page)
*Clean login interface with role selection*

### Admin Dashboard
![Admin Dashboard](https://via.placeholder.com/800x500/0a0a15/ff6699?text=Admin+Dashboard)
*Comprehensive vendor and parent management*

### Parent Dashboard
![Parent Dashboard](https://via.placeholder.com/800x500/0a0a15/6699ff?text=Parent+Dashboard)
*Transaction history and top-up system*

### Business Dashboard
![Business Dashboard](https://via.placeholder.com/800x500/0a0a15/ffcc66?text=Business+Dashboard)
*Cashier system and menu management*

## 🔐 Security Notes

⚠️ **Important:** This is a **demonstration/prototype** application.

**Current Limitations:**
- Hardcoded authentication credentials
- No actual backend validation
- Data stored in browser memory only
- No encryption or secure communication

**For Production Use:**
- Implement proper backend authentication
- Use secure password hashing (bcrypt, Argon2)
- Add HTTPS/SSL encryption
- Implement JWT or session-based auth
- Add database for persistent storage
- Include input validation and sanitization
- Add CSRF protection
- Implement rate limiting

## 🚧 Development Notes

### Adding New Features

**To add a new vendor:**
```javascript
vendors.push({
    id: vendors.length + 1,
    name: 'New Vendor',
    contact: 'Contact Name',
    email: 'email@example.com',
    phone: '(555) 555-5555',
    status: 'active',
    todaySales: 0,
    monthSales: 0,
    orders: 0,
    rating: 0,
    menuItems: 0
});
displayVendors();
```

**To add a new menu item:**
```javascript
menuItems.push({
    id: menuItems.length + 1,
    name: 'Item Name',
    price: 9.99,
    category: 'Main',
    sales: 0
});
displayMenu();
```

### Customization

**Change accent color:**
```css
/* In style.css, replace #ff6699 with your color */
:root {
    --primary-color: #ff6699;
    --primary-light: rgba(255, 102, 153, 0.2);
}
```

**Change fonts:**
```css
/* In style.css, update @import and font-family */
@import url('https://fonts.googleapis.com/css2?family=YourFont&display=swap');

body {
    font-family: 'YourFont', sans-serif;
}
```

## 📝 Known Issues

- Data resets on page reload (by design - demo only)
- No persistent storage
- Limited error handling
- No backend validation

## 🗺️ Roadmap

### Version 2.0 (Future)
- [ ] Backend integration (Node.js/PHP)
- [ ] Real database (MySQL/PostgreSQL)
- [ ] User registration system
- [ ] Email notifications
- [ ] Receipt generation (PDF)
- [ ] Mobile app version
- [ ] Payment gateway integration
- [ ] Multi-language support
- [ ] Dark/Light theme toggle
- [ ] Advanced reporting with charts

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Contribution Guidelines
- Follow existing code style
- Test on multiple browsers
- Update README if needed
- Add comments for complex logic
- Keep commits atomic and descriptive

## 📄 License

This project is licensed under the MIT License - see below for details:

```
MIT License

Copyright (c) 2024 School Meal Payment System

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 👨‍💻 Author

**Kyrul**
- GitHub: [@Kyrul-com](https://github.com/Kyrul-com)

## 🙏 Acknowledgments

- Design inspired by [osu!](https://osu.ppy.sh/)
- Fonts by [Google Fonts](https://fonts.google.com/)
- Icons: Unicode Emojis

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Known Issues](#-known-issues) section
2. Search existing GitHub issues
3. Create a new issue with detailed description
4. Contact via email

## 🌟 Show Your Support

Give a ⭐️ if this project helped you!

---

**Made with ❤️ for schools and communities**

*Last Updated: December 2024*
