## Overview

The TripDetails component in React displays detailed information about a specific trip, including its title, description, start and end dates, and a list of meetings associated with the trip. It provides functionalities to add new meetings, delete existing meetings, and toggle the add meeting form.

## Features

- **Fetching Trip Details:** Retrieves trip details from the backend using `fetchTrip(id)` upon component mount.
- **Deleting Meetings:** Allows deletion of individual meetings using `deleteMeeting(id, meetingId)`.
- **Adding Meetings:** Enables users to add new meetings to the trip through a form.
- **Toggle Add Meeting Form:** Toggles the visibility of the add meeting form.

## Dependencies

- **react:** Core library for building user interfaces in React.
- **react-router-dom:** Used for routing and navigation in React applications.
- **@heroicons/react/outline:** Provides SVG icon components.
- **../services/tripService:** Custom service for interacting with the backend API to fetch trip details, delete meetings, and add meetings.

## Usage

To integrate the TripDetails component into your project:

1. Ensure the necessary dependencies are installed (`react`, `react-router-dom`, `@heroicons/react/outline`).
2. Implement the TripDetails component in your React application, providing the required `id` parameter through React Router.

## Component Structure

The component is structured into the following sections:

- **Trip Details:** Displays the trip's title, description, start and end dates.
- **Meetings:** Lists all meetings associated with the trip, with an option to delete each meeting.
- **Add Meeting Form:** A form to add a new meeting, toggled by a button.
