# DVN Club Website

A web-based platform developed for **DVN Club** using Flask and PostgreSQL. This project is created primarily for testing and experimenting with web development, database integration, image management, and admin dashboard functionality.

## Live Demo

🌐 **Website:** [Add your deployed website URL here](https://dvnweb.up.railway.app)

## Features

### 1. Home Page
- Club introduction and landing page.
- Contact form for visitors to send messages.
- Submitted messages are stored in PostgreSQL.

### 2. Team Page
- Displays club team members and their details.
- Dynamically fetches team information from PostgreSQL.
- Displays team member profile images hosted on Cloudinary.

### 3. Admin Dashboard

**Message Viewer**
- View all messages submitted through the contact form.
- Retrieve messages from the PostgreSQL database.
- Delete unwanted messages.

**Team Editor**
- Modify team member details.
- Update team member profile images.
- Manage team information stored in PostgreSQL.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| PostgreSQL | Relational database |
| Railway | Database hosting |
| Supabase | PostgreSQL database hosting |
| Cloudinary | Image hosting and management |
| HTML, CSS & JavaScript | FrontEnd |

## Project Architecture

```text
              DVN CLUB WEBSITE
                     |
             Flask Application
                     |
          +----------+----------+
          |                     |
       Frontend              Admin Panel
          |                     |
     +----+----+           +----+------+
     |         |           |           |
    Home      Team       Messages   Team Editor
     |         |           |           |
     +---------+-----------+-----------+
                     |
                 PostgreSQL
                     |
                 Cloudinary
              (Profile Images)
```

## Project Purpose

This project is developed for testing and learning purposes, focusing on:

- Flask-based web application development.
- PostgreSQL database integration.
- CRUD operations for team management.
- Admin dashboard functionality.
- Cloudinary image upload and deletion.
- Dynamic image URL management.
- Contact form and message management.



## Project Information

- **Project Name:** DVN Club Website
- **Framework:** Flask
- **Database:** PostgreSQL
- **Image Storage:** Cloudinary
