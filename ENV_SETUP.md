# Environment Setup Guide

## Setting Up Your API Key

This project requires a Google Gemini API key to function.

### Step 1: Get Your API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy your API key

### Step 2: Create .env File

1. In the project root directory, create a file named `.env`
2. Add the following content:

```bash
# PRISM Environment Variables

# Google Gemini API Key
VITE_GEMINI_API_KEY=your_actual_api_key_here
```

3. Replace `your_actual_api_key_here` with your actual API key from Step 1

### Step 3: Restart Development Server

After creating the `.env` file, restart your development server:

```bash
npm run dev
```

## Important Security Notes

- ⚠️ **NEVER** commit your `.env` file to Git
- ⚠️ The `.env` file is already in `.gitignore` to prevent accidental commits
- ⚠️ If you accidentally expose your API key, regenerate it immediately at Google AI Studio
- ✅ The `.env.example` file is safe to commit (it contains no real keys)

## For Contributors

If you're setting up this project for the first time:

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and add your API key

3. Never share your `.env` file with anyone
