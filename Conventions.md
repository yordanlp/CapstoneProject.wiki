# Conventions for backend

## Conventions for services

Services should return a dictionary with the following structure

- In case of success

{
  "success": true,
  "data": { //Here the data can be an object or an array
    // The actual data payload
  }
}


- In case of failure

{
  "success": false,
  "error": {
    "message": ["A descriptive error message", ...],
    "code": 404  // The HTTP status code or a custom error code
  }
}

