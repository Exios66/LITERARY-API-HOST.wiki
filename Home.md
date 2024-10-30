Welcome to the LITERARY-API-HOST wiki!

https://opentdb.com/api.php?amount=10&category=9&difficulty=hard&type=multiple

```yaml
openapi: 3.1.0
info:
  title: OpenTrivia API
  description: API for retrieving trivia questions from the OpenTrivia Database.
  version: 1.0.0
servers:
  - url: https://opentdb.com
    description: Main production server
paths:
  /api.php:
    get:
      operationId: getTriviaQuestions
      summary: Retrieve trivia questions
      description: Fetches a list of trivia questions with optional parameters to specify the amount, category, difficulty, type, and token.
      parameters:
        - name: amount
          in: query
          required: true
          description: The number of questions to retrieve.
          schema:
            type: integer
            minimum: 1
            default: 10
        - name: category
          in: query
          required: false
          description: Category ID to filter questions by category.
          schema:
            type: integer
        - name: difficulty
          in: query
          required: false
          description: Difficulty level of questions (easy, medium, or hard).
          schema:
            type: string
            enum: [easy, medium, hard]
        - name: type
          in: query
          required: false
          description: Type of question (multiple or boolean).
          schema:
            type: string
            enum: [multiple, boolean]
        - name: token
          in: query
          required: false
          description: Session token to avoid repeated questions.
          schema:
            type: string
      responses:
        '200':
          description: A list of trivia questions
          content:
            application/json:
              schema:
                type: object
                properties:
                  response_code:
                    type: integer
                    description: Response code indicating the status of the request.
                  results:
                    type: array
                    description: Array of trivia question objects.
                    items:
                      $ref: '#/components/schemas/TriviaQuestion'
components:
  schemas:
    TriviaQuestion:
      type: object
      properties:
        category:
          type: string
          description: The category of the question
        type:
          type: string
          description: The type of question (multiple choice or boolean)
        difficulty:
          type: string
          description: The difficulty level of the question
        question:
          type: string
          description: The text of the trivia question
        correct_answer:
          type: string
          description: The correct answer to the question
        incorrect_answers:
          type: array
          description: A list of incorrect answer choices
          items:
            type: string
```

