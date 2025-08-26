# oddball-code-challenge-repo-1756213919849-bergman-full-stack-engineer

# Coding Challenge

## Problem Description
Hello Josh! As a Full Stack Engineer, you'll be tasked with building and optimizing form-related services for a federal website. For this challenge, you are required to implement a dynamic schema-based form that utilizes React and Ruby on Rails as the backend. Your goal is to create a reusable component that validates user input and handles form submissions securely.

The deadline for this challenge is 90 minutes. 

## Requirements
1. **Frontend (React)**:
   - Create a form component that dynamically builds its fields based on a JSON schema.
   - Implement validation for each field based on the schema definitions (e.g., required fields, types).
   - Ensure that the form is compliant with WCAG and Section 508 accessibility standards.
   - Use the VA Design System styling for the form elements.
   - Handle form submission through a secure API call to the backend.

2. **Backend (Ruby on Rails)**:
   - Create a simple Rails API that receives form submissions and validates the incoming data.
   - Ensure that the API is secure and responds with appropriate success and error messages.
   - Implement logging for form submissions.

3. **General**:
   - Use Git for version control during the development process.
   - Follow best practices for code organization and documentation.

## Technical Specifications
- **Frontend**: React (using functional components and hooks)
- **Backend**: Ruby on Rails (API mode)
- **Validation**: Implement validation logic for form fields
- **Data Handling**: Use JSON for data exchange between frontend and backend

## Evaluation Criteria
- Correctness: Does the form correctly render based on the provided schema?
- Validation: Are the fields properly validated, and do error messages display as expected?
- Accessibility: Does the form meet accessibility standards?
- Code Quality: Is the code well-organized, readable, and documented?
- Security: Is the API secure and does it handle data appropriately?

## Submission Instructions
1. Fork the provided GitHub repository and implement your solution.
2. Commit your changes regularly, documenting your thought process in the commit messages.
3. Create a README.md file in the root of your project that explains your approach and how to run your application.
4. Once completed, submit a pull request to the original repository with your changes.

## Starter Code Files

### `form_schema.json`
```json
{
  "title": "Sample Form",
  "type": "object",
  "properties": {
    "firstName": {
      "type": "string",
      "title": "First Name",
      "minLength": 1
    },
    "lastName": {
      "type": "string",
      "title": "Last Name",
      "minLength": 1
    },
    "email": {
      "type": "string",
      "title": "Email",
      "format": "email"
    },
    "age": {
      "type": "integer",
      "title": "Age",
      "minimum": 0
    }
  },
  "required": ["firstName", "lastName", "email"]
}
```

### `FormComponent.js`
```javascript
import React, { useState } from 'react';

const FormComponent = ({ schema }) => {
  const [formData, setFormData] = useState({});
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };

  const validateForm = () => {
    let validationErrors = {};
    // Add validation logic here
    return validationErrors;
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    const validationErrors = validateForm();
    if (Object.keys(validationErrors).length > 0) {
      setErrors(validationErrors);
      return;
    }

    try {
      const response = await fetch('/api/submit_form', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(formData)
      });
      
      if (!response.ok) throw new Error('Network response was not ok');
      // Handle successful submission
    } catch (error) {
      console.error('Error submitting form:', error);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {schema.properties && Object.keys(schema.properties).map(key => (
        <div key={key}>
          <label>{schema.properties[key].title}</label>
          <input
            type={schema.properties[key].type === 'integer' ? 'number' : 'text'}
            name={key}
            onChange={handleChange}
          />
          {errors[key] && <span>{errors[key]}</span>}
        </div>
      ))}
      <button type="submit">Submit</button>
    </form>
  );
};

export default FormComponent;
```

### `routes.rb`
```ruby
Rails.application.routes.draw do
  post 'submit_form', to: 'forms#submit'
end
```

### `forms_controller.rb`
```ruby
class FormsController < ApplicationController
  def submit
    # Add form submission logic here
    render json: { message: 'Form submitted successfully' }, status: :ok
  end
end
```

**Note:** There are hidden bugs in the code files that you will need to identify and fix as part of the challenge. Good luck!