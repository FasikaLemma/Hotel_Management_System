# Hotel Management System

A Windows desktop app for running a hotel's front desk, built with C# and Windows Forms on a MySQL database.

## Features

- Login and account management with user roles
- Manage rooms, room types and availability
- Manage clients and employees
- Create, update and cancel reservations

A booked room becomes unavailable to other guests until its reservation is cancelled. Database queries use parameters, which protects them against SQL injection.

## Built with

C#, .NET Framework 4.7.2, Windows Forms, MySQL

## Run it locally

You need Windows, Visual Studio and MySQL.

1. Run `Hotel_System/hotelSystem.sql` in MySQL to create the database and sample data.
2. Set an environment variable called `HOTEL_DB_PASSWORD` to your MySQL root password, then restart Visual Studio.
3. Open `Hotel_System.sln` and press **Start**.
