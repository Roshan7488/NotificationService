# Notification Service

A backend notification service built using Node.js and Express.js. It handles notification requests from the Movie Booking application and processes pending notifications asynchronously.

## Features

- Handles notification requests from the Movie Booking service.
- Stores notification details in MongoDB.
- Processes pending notifications using scheduled cron jobs.
- Updates notification status after processing.
- Supports communication between separate backend services.

## Tech Stack

- **Node.js** – JavaScript runtime
- **Express.js** – Backend framework
- **MongoDB** – Database
- **Mongoose** – MongoDB object modeling
- **Node-Cron** – Scheduled background jobs
- **Nodemailer** – Email handling (if configured in your implementation)

## Project Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Roshan7488/NotificationService.git
```

### 2. Navigate to the Project

```bash
cd NotificationService
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=3001
MONGO_URI=your_mongodb_connection_string
```

Add any other environment variables required by your implementation.

### 5. Start the Service

```bash
npm start
```

The notification service will start on the configured port.

## How It Works

1. The Movie Booking service sends notification requests to the Notification Service.
2. Notification details are stored in MongoDB with a pending status.
3. A scheduled cron job checks for pending notifications.
4. The service processes the pending notifications.
5. After successful processing, the notification status is updated.

## Project Architecture

The Notification Service runs independently from the Movie Booking backend and communicates with it through API requests.

## Author

**Roshan Kumar**

- GitHub: https://github.com/Roshan7488
-LinkedIn: www.linkedin.com/in/roshankumar7488
