# Get Population Groups

## OpenAPI Specification

```yaml
openapi: 3.0.1
info:
  title: ''
  description: ''
  version: 1.0.0
paths:
  /api/groups:
    get:
      summary: Get Population Groups
      deprecated: false
      description: ''
      tags:
        - Population Groups
      parameters:
        - name: X-Requested-With
          in: header
          description: ''
          required: true
          example: XMLHttpRequest
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                - email
                - password
              x-apidog-orders:
                - email
                - password
            example:
              email: admin@gmail.com
              password: password
      responses:
        '200':
          description: ''
          content:
            application/json:
              schema:
                type: object
                properties: {}
                x-apidog-orders: []
          headers: {}
          x-apidog-name: Success
      security:
        - bearer: []
      x-apidog-folder: Population Groups
      x-apidog-status: released
      x-run-in-apidog: https://app.apidog.com/web/project/967216/apis/api-18228094-run
components:
  schemas: {}
  securitySchemes:
    bearer:
      type: http
      scheme: bearer
servers: []
security: []

```