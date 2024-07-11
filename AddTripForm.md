
Copy code
# Overview

`AddTripForm` is a React component that provides a form for users to add new trips. It uses Formik for form state management and validation with Yup for schema validation. When a trip is successfully added, the new trip data is passed back to the parent component.

## File Location

The component is located in:

```bash
src/components/AddTripForm.js
Dependencies
react
formik
yup
../services/tripService (custom service for creating a trip)
Props
onTripAdded
Type: Function
Description: A callback function that is called with the new trip data once a trip is successfully added.
Component Details
Form Fields
Title: A text input field for the trip's title. It is required.
Description: A textarea for the trip's description. It is required.
Start Trip: A datetime-local input for the trip's start date and time. It is required.
End Trip: A datetime-local input for the trip's end date and time. It is required.
Validation Schema
The validation schema is defined using Yup:

javascript
Copy code
Yup.object({
  title: Yup.string().required('Title is required'),
  description: Yup.string().required('Description is required'),
  startTrip: Yup.date().required('Start date is required').nullable(),
  endTrip: Yup.date().required('End date is required').nullable(),
});
Form Submission
On form submission:

The form values are validated.
If valid, a new trip is created using the createTrip function from tripService.
The onTripAdded callback is called with the new trip data.
The form is reset.
Errors are handled and logged to the console.
Styling
The component uses Tailwind CSS for styling. Make sure Tailwind CSS is set up in your project to apply the styles correctly.

Error Handling
If there is an error creating the trip, it is logged to the console. Optionally, you can implement user-friendly error messages or notifications.