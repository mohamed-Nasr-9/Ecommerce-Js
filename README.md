# Ecommerce JS Project

A full-featured ecommerce website built with vanilla JavaScript, Firebase, and AI-powered chat assistant.

## Features

- 🛍️ Product catalog with categories
- 🛒 Shopping cart functionality
- 💳 Checkout process
- 👤 User authentication (login/register)
- 👨‍💼 Admin panel
- 🤖 AI-powered chat assistant (powered by Groq)
- 📱 Responsive design

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/mohamed-Nasr-9/Ecommerce-JS.git
cd Ecommerce-JS
```

### 2. Configure Environment Variables

1. Copy `.env.example` to create your own configuration file:
   ```bash
   cp .env.example .env
   ```

2. **Get Firebase Credentials:**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project or use an existing one
   - Go to Project Settings → General
   - Scroll down to "Your apps" and click on the web icon (</>)
   - Copy your Firebase configuration

3. **Get Groq API Key:**
   - Go to [Groq Console](https://console.groq.com/keys)
   - Sign up for a free account
   - Generate a new API key

4. **Update Configuration Files:**
   - Open `public/Ai.js` and replace the placeholder values with your actual credentials
   - Open `public/ai.html` and replace the placeholder values with your actual credentials

### 3. Firebase Setup

1. In Firebase Console, enable:
   - **Authentication** → Email/Password
   - **Firestore Database** → Create database in production mode
   - **Storage** → Enable for product images

2. Create Firestore collections:
   - `products` - for product data
   - `users` - for user information
   - `orders` - for order history

### 4. Run the Project

You can run this project using:

**Option 1: Firebase Hosting**
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase serve
```

**Option 2: Simple HTTP Server**
```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server public -p 8000
```

Then open: `http://localhost:8000`

## Project Structure

```
Ecommerce-Js-Project-main/
├── public/
│   ├── index.html          # Home page
│   ├── product.html        # Product details
│   ├── cart.html           # Shopping cart
│   ├── checkout.html       # Checkout page
│   ├── login.html          # Login page
│   ├── register.html       # Registration page
│   ├── profile.html        # User profile
│   ├── admin.html          # Admin panel
│   ├── ai.html             # AI chat interface
│   ├── Ai.js               # AI chat logic
│   └── *.css               # Styling files
├── firebase.json           # Firebase configuration
├── .gitignore             # Git ignore rules
├── .env.example           # Environment variables template
└── README.md              # This file
```

## Security Notes

⚠️ **Important:** 
- Never commit your actual API keys to Git
- Keep your `.env` file private
- The `.gitignore` file is configured to prevent accidental commits of sensitive data
- For production, consider using environment variables or a backend API to secure your keys

## Technologies Used

- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Backend:** Firebase (Firestore, Authentication, Storage)
- **AI:** Groq API (Llama 3.1 model)
- **Hosting:** Firebase Hosting

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you encounter any issues or have questions, please open an issue on GitHub.

---

**Note:** This project requires valid Firebase and Groq API credentials to function properly. Make sure to set up your own credentials before running the application.
