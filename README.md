# 🍽️ Restaurant Billing System

A complete, responsive restaurant billing web application with admin authentication, menu management, cart system, payment processing, and comprehensive sales reports.

## ✨ Features

### 🔐 Authentication
- **Gmail-based Admin Login** - Secure authentication using Google OAuth
- **Session Management** - Server-side session tracking
- **Protected Routes** - All pages require authentication
- **User Profile Display** - Shows logged-in admin name

### 📋 Menu Management
- Add, Edit, and Delete menu items
- Set prices for each item
- Real-time menu updates

### 🛒 Cart System
- Add items to cart with one click
- Adjust quantities
- Remove items
- Clear entire cart
- Real-time total calculation

### 💳 Payment Processing
- **UPI Payment** - QR code display with custom QR upload
- **Cash Payment** - Direct cash transaction recording
- Order confirmation and storage

### 📊 Sales Reports
- **Multiple Time Periods**: Daily, Weekly, Monthly, Yearly
- **Summary Statistics**: Total sales, transaction count, average order
- **Payment Method Breakdown**: UPI vs Cash analysis
- **Item-wise Sales**: Top selling items with quantities
- **Transaction History**: Detailed view of all orders
- **Export Options**: PDF and Excel export
- **Reset All Orders**: Clear all transaction data
- **Select & Delete**: Choose specific orders to delete

### 📱 Responsive Design
- **Mobile Optimized** - Works perfectly on phones
- **Tablet Friendly** - Optimized for tablet screens
- **Desktop Ready** - Full-featured on computers
- **Touch-Friendly** - Large buttons and easy navigation

## 🚀 Quick Start

### 1. Setup Database
```sql
CREATE DATABASE restaurant_billing;
```

### 2. Configure Database
Edit `api/config.php`:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'your_username');
define('DB_PASS', 'your_password');
define('DB_NAME', 'restaurant_billing');
```

### 3. Configure Admin Email
Edit `api/config.php` - `getAdminEmails()` function:
```php
function getAdminEmails() {
    return [
        'your-email@gmail.com'  // Your Gmail address
    ];
}
```

### 4. Setup Google OAuth
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create OAuth 2.0 credentials
3. Copy your Client ID
4. Edit `login.html` and replace `YOUR_GOOGLE_CLIENT_ID`

### 5. Start Server
```bash
cd C:\restaurant-billing
php -S localhost:8000
```

### 6. Access Application
Open browser: `http://localhost:8000/login.html`

## 📁 Project Structure

```
restaurant-billing/
├── api/                    # Backend API
│   ├── config.php         # Database & admin config
│   ├── verify-login.php   # Google login verification
│   ├── verify-token.php   # Session validation
│   └── logout.php         # Logout handler
├── css/                   # Stylesheets
│   ├── style.css         # Main styles
│   ├── login.css         # Login page styles
│   └── reports.css       # Reports page styles
├── js/                    # JavaScript modules
│   ├── auth.js           # Authentication
│   ├── app.js            # Main app logic
│   ├── cart.js           # Cart functionality
│   ├── menu.js           # Menu management
│   ├── reports.js        # Reports & analytics
│   └── storage.js        # LocalStorage utilities
├── images/                # Image assets
├── index.html            # Main billing page
├── login.html            # Login page
├── menu-management.html  # Menu management
├── reports.html          # Sales reports
├── database.sql          # Database schema
├── SETUP.md              # Detailed setup guide
└── DEPLOYMENT.md         # Deployment instructions
```

## 🎯 How to Use

### For Admins:
1. **Login** - Use your Gmail account
2. **Manage Menu** - Add/edit/delete items and prices
3. **Process Orders** - Add items to cart, process payments
4. **View Reports** - Check sales, export data, manage orders
5. **Delete Orders** - Select specific orders to delete
6. **Reset Data** - Clear all orders if needed

### Reports Features:
- **Filter by Time**: Click Daily/Weekly/Monthly/Yearly buttons
- **Export Data**: Click Export PDF or Export Excel
- **Select to Delete**: Click "Select to Delete" button, check orders, then delete
- **Reset All**: Click "Reset All" to clear all orders (with confirmation)

## 📱 Mobile Usage

The application is fully responsive:
- **Navigation** - Collapsible menu on mobile
- **Touch Controls** - Large, easy-to-tap buttons
- **Optimized Layouts** - Content adapts to screen size
- **Mobile Payments** - Easy QR code scanning

## 🔒 Security

- Admin-only access via Gmail authentication
- Server-side session management
- Protected API endpoints
- Secure token storage
- Email whitelist for admin access

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Backend**: PHP 7.4+
- **Database**: MySQL/MariaDB
- **Authentication**: Google OAuth 2.0
- **Storage**: LocalStorage (client) + MySQL (server)

## 📝 Notes

- All order data is stored in browser's localStorage
- Admin login data is stored in MySQL database
- Database tables are auto-created on first use
- Works offline for menu/cart (after initial load)
- Requires internet for login and reports export

## 🐛 Troubleshooting

**Login not working?**
- Check Google Client ID in `login.html`
- Verify email in `api/config.php`
- Check browser console for errors

**Database errors?**
- Verify credentials in `api/config.php`
- Ensure MySQL is running
- Check database permissions

**Mobile display issues?**
- Clear browser cache
- Check viewport meta tag
- Test in different browsers

## 📄 License

This project is ready for use in your restaurant.

## 🎉 Status

✅ **Application is COMPLETE and ready for deployment!**

All features have been implemented and tested. The application is production-ready.

---

**Need Help?** Check `SETUP.md` for detailed setup instructions or `DEPLOYMENT.md` for deployment guide.
