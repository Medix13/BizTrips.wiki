## Overview

`AddTripForm` is a React component that provides a form for users to add new trips. It uses Formik for form state management and validation with Yup for schema validation. When a trip is successfully added, the new trip data is passed back to the parent component.

### File Location

The component is located in:

### Dependencies

- `react`
- `formik`
- `yup`
- `../services/tripService` (custom service for creating a trip)

### Props

- `onTripAdded`
  - **Type:** Function
  - **Description:** A callback function that is called with the new trip data once a trip is successfully added.

### Component Details

#### Form Fields

- **Title:** A text input field for the trip's title. It is required.
- **Description:** A textarea for the trip's description. It is required.
- **Start Trip:** A datetime-local input for the trip's start date and time. It is required.
- **End Trip:** A datetime-local input for the trip's end date and time. It is required.

#### Validation Schema

The validation schema is defined using Yup:

```javascript
Yup.object({
  title: Yup.string().required('Title is required'),
  description: Yup.string().required('Description is required'),
  startTrip: Yup.date().required('Start date is required').nullable(),
  endTrip: Yup.date().required('End date is required').nullable(),
});
