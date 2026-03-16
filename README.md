

A RESTful Node.js backend deployed on AWS EC2 with CI/CD via GitHub Actions and monitoring via CloudWatch.

## Endpoints
- GET  /health       - Server health check
- GET  /api/items    - Get all items
- POST /api/items    - Create an item (body: { "name": "value" })

## Stack
Node.js, Express, AWS EC2, IAM, CloudWatch, GitHub Actions, Nginx, PM2