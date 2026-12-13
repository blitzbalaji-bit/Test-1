# Simple Task Manager

A lightweight, responsive task manager built with plain HTML, CSS and JavaScript.

## Features
- Add, edit and delete tasks
- Set priority, status and due date
- Mark tasks complete with a checkbox
- Filter by status and search by title or description
- Dashboard counts for total, to-do, in-progress and completed tasks
- Automatically saves data in browser Local Storage
- Responsive layout for desktop and mobile

## Project structure
There are no subdirectories. All project files are in the repository root:

- `index.html` — complete application (HTML, CSS and JavaScript)

## Run locally
Open `index.html` in a modern web browser.

## Deploy with GitHub and Vercel
1. Create a new GitHub repository.
2. Extract this ZIP file and upload `index.html` and `README.md` to the repository root.
3. In Vercel, choose **Add New → Project** and import the GitHub repository.
4. Use the following settings:
   - Framework Preset: **Other**
   - Build Command: leave blank
   - Output Directory: leave blank (or `.` if Vercel requires a value)
   - Install Command: leave blank
5. Deploy.

No build step, package installation, environment variables or subdirectories are required.

## Important data note
Tasks are saved in the browser's Local Storage on the device and browser where they are created. They are not synced between devices or users. Clearing browser data may remove saved tasks.
