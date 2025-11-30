# Getting Started with FocusFlow AI - Beginner's Guide

Welcome! This guide will help you run FocusFlow AI on your computer, even if you've never done this before.

## What You Need

FocusFlow AI is a web application that runs in your browser. To run it, you need:
- **Node.js** - A tool that lets you run JavaScript applications on your computer
- **npm** - A package manager that comes with Node.js (it downloads and manages code libraries)

Think of Node.js like a kitchen, and npm like a grocery delivery service that brings ingredients (code libraries) to your kitchen.

## Step 1: Install Node.js

1. Go to: https://nodejs.org/
2. Download the **LTS version** (the green button that says "Recommended for Most Users")
3. Run the installer
4. Click "Next" through all the steps (the default settings are fine)
5. Restart your computer after installation

## Step 2: Verify Installation

After restarting, let's check if Node.js and npm are installed:

1. Open **Command Prompt** (search for "cmd" in Windows Start menu)
2. Type this command and press Enter:
   ```
   node --version
   ```
   You should see something like: `v20.x.x`

3. Type this command and press Enter:
   ```
   npm --version
   ```
   You should see something like: `10.x.x`

If you see version numbers, great! You're ready to continue.

## Step 3: Navigate to Your Project Folder

In Command Prompt, you need to go to the folder where FocusFlow AI is located.

If your project is in a folder like `C:\Users\YourName\FocusFlowAI`, type:
```
cd C:\Users\YourName\FocusFlowAI
```

**Tip:** You can drag and drop the folder into Command Prompt to automatically type the path!

## Step 4: Install Dependencies

Now we'll download all the code libraries (dependencies) that FocusFlow AI needs:

Type this command and press Enter:
```
npm install
```

This will take 1-3 minutes. You'll see a lot of text scrolling - that's normal! npm is downloading everything the app needs.

## Step 5: Start the Application

Once installation is complete, type:
```
npm run dev
```

You should see something like:
```
  VITE v5.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

## Step 6: Open in Your Browser

1. Open your web browser (Chrome, Firefox, Edge, etc.)
2. Go to: **http://localhost:5173/**
3. You should see FocusFlow AI running!

## Using the App

1. Click the **blue + button** in the bottom-right corner to add your first task
2. Fill in the task details (title, deadline, estimated time, etc.)
3. Go to **Settings** to configure your working hours and preferences
4. Go to **Schedule** and click **"Generate Schedule"** to create your plan
5. Check **AI Insights** for personalized productivity tips

## Stopping the App

When you're done:
1. Go back to Command Prompt
2. Press `Ctrl + C`
3. Type `Y` and press Enter

## Starting Again Later

Next time you want to use the app:
1. Open Command Prompt
2. Navigate to your project folder: `cd C:\Users\YourName\FocusFlowAI`
3. Type: `npm run dev`
4. Open browser to: http://localhost:5173/

## Troubleshooting

**Problem:** "npm is not recognized"
- **Solution:** Node.js isn't installed correctly. Try reinstalling Node.js and restart your computer.

**Problem:** Port 5173 is already in use
- **Solution:** Close any other Command Prompt windows running the app, or restart your computer.

**Problem:** The page shows errors
- **Solution:** Make sure you ran `npm install` first before `npm run dev`

## Need More Help?

If you get stuck, you can:
1. Close everything and start from Step 3 again
2. Make sure you're in the correct folder
3. Try restarting your computer

---

**That's it!** You're now running a real web application on your computer. Pretty cool, right? 🚀
