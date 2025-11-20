# Restaurant Billing System - Admin Login Setup Guide

## Overview
This application now includes Gmail-based admin authentication. Only authorized admin users can access the system.

## Prerequisites
1. PHP 7.4 or higher with MySQL/MariaDB
2. A Google Cloud account
3. Web server (Apache/Nginx) or PHP built-in server

## Setup Instructions

### 1. Database Setup

1. Create a MySQL database:
```sql
CREATE DATABASE restaurant_billing;
```

2. Update database credentials in `api/config.php`:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'your_username');
define('DB_PASS', 'your_password');
define('DB_NAME', 'restaurant_billing');
```

3. The database tables will be created automatically on first API call.

### 2. Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the **Google+ API**:
   - Navigate to "APIs & Services" > "Library"
   - Search for "Google+ API" and enable it
4. Create OAuth 2.0 credentials:
   - Go to "APIs & Services" > "Credentials"
   - Click "Create Credentials" > "OAuth client ID"
   - Choose "Web application"
   - Add authorized JavaScript origins:
     - `http://localhost` (for local development)
     - Your production domain (e.g., `https://yourdomain.com`)
   - Add authorized redirect URIs:
     - `http://localhost/login.html`
     - Your production login page URL
5. Copy your **Client ID**

### 3. Configure Google Client ID

1. Open `login.html`
2. Find this line:
```html
data-client_id="YOUR_GOOGLE_CLIENT_ID"
```
3. Replace `YOUR_GOOGLE_CLIENT_ID` with your actual Google Client ID

### 4. Configure Admin Email

1. Open `api/config.php`
2. Find the `getAdminEmails()` function
3. Replace `'your-email@gmail.com'` with your actual Gmail address:
```php
function getAdminEmails() {
    return [
        'your-actual-email@gmail.com'  // Your Gmail address
    ];
}
```

### 5. Start the Application

#### Using PHP Built-in Server:
```bash
cd C:\restaurant-billing
php -S localhost:8000
```

#### Using Apache/Nginx:
- Place the project in your web server's document root
- Ensure PHP is enabled
- Access via your configured domain

### 6. Access the Application

1. Open your browser and navigate to `http://localhost:8000/login.html` (or your server URL)
2. Click "Sign in with Google"
3. Select your authorized Gmail account
4. You'll be redirected to the main billing page after successful authentication

## Security Notes

1. **Production Deployment:**
   - Use HTTPS in production
   - Update Google OAuth redirect URIs to use HTTPS
   - Secure your database credentials
   - Consider using environment variables for sensitive data

2. **Token Verification:**
   - The current implementation decodes the JWT token locally
   - For production, consider verifying tokens with Google's API endpoint
   - Add token expiration checks

3. **Database Security:**
   - Use strong database passwords
   - Limit database user permissions
   - Regularly backup your database

## File Structure

```
restaurant-billing/
├── api/
│   ├── config.php          # Database configuration
│   ├── verify-login.php    # Handles Google login verification
│   ├── verify-token.php    # Verifies session tokens
│   └── logout.php          # Handles logout
├── css/
│   ├── style.css           # Main styles
│   └── login.css           # Login page styles
├── js/
│   ├── auth.js             # Authentication module
│   ├── app.js              # Main application logic
│   ├── cart.js             # Cart functionality
│   ├── menu.js             # Menu management
│   ├── reports.js          # Reports functionality
│   └── storage.js           # Local storage utilities
├── login.html              # Login page
├── index.html              # Main billing page
├── menu-management.html   # Menu management page
└── reports.html            # Reports page
```

## Troubleshooting

### Login not working?
- Check that your Google Client ID is correctly set in `login.html`
- Verify your email is in the `getAdminEmails()` function in `api/config.php`
- Check browser console for JavaScript errors
- Verify PHP error logs for backend issues

### Database connection errors?
- Verify database credentials in `api/config.php`
- Ensure MySQL service is running
- Check database user has proper permissions

### Google Sign-In button not showing?
- Verify Google Client ID is set correctly
- Check browser console for errors
- Ensure you're accessing via HTTP/HTTPS (not file://)

## Support

For issues or questions, check:
- PHP error logs
- Browser developer console
- Database connection status
- Google Cloud Console for OAuth configuration

