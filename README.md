# Family Photo Album

ASP.NET Core web application created for family use, allowing photos to be stored and organized
into folders with additional metadata.

This project was developed as a university coursework assignment and runs locally using a
SQLite database, so no additional setup is required.

## Technologies
- C#
- ASP.NET Core
- Entity Framework Core
- SQLite

## Description
The application allows users to create photo folders with metadata such as name, date, location,
persons and folder color. Images can be uploaded to folders and are stored using their full file paths.

The system supports both User and Admin modes with different functionalities.

## User Features
- Create folders with custom color, name and date
- Filter folders by:
  - location
  - date
  - listed persons
- View folder details on selection
- Edit and delete folders
- Mark folders as favorites
- List favorite folders
- Display photo distribution using a pie chart
- View folder contents
- Choose between three image display sizes
- Upload one or multiple images to a folder
- Delete images from a folder

## Admin Features
- Create and delete users
- View all created folders
- Display image statistics on a line chart based on folder dates
- Export folder data to XML format
- Download selected folders as a ZIP archive containing all images

## Running the application
1. Clone the repository
2. Open the solution in Visual Studio
3. Run the project (IIS Express or Kestrel)

The SQLite database is included and used automatically on startup.

## Purpose
The goal of this project was to practice backend-focused web development, object-oriented
programming, and working with ASP.NET Core and Entity Framework Core.
