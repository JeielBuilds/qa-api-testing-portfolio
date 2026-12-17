# qa-api-testing-portfolio

## Day 1: JSONPlaceholder

Tested the JSONPlaceholder API using Postman.

### Requests
- `GET /posts/1` — checks the status, response time, content type and post fields.
- `GET /posts` — checks the status, response array and post fields.

### Run the collection
Download `JSONPlaceholder.postman_collection.json` and import it into Postman. Run the collection to execute both requests and view the test results.

## Day 2: Filtering posts and nested comments

Tested JSONPlaceholder requests in Postman:

- `GET /posts?userId=2` — checks the filtered posts response and verifies the returned posts belong to the requested user.
- `GET /posts/1/comments` — checks the comments response structure and verifies the comments belong to post 1.

Added tests for the response status, response time, content type, response structure and data relationships.

## Day 3: POST, PUT, PATCH and DELETE

Practised creating, replacing, partially updating and deleting posts with JSONPlaceholder in Postman. Added request bodies and checked the responses, including status codes, content type and returned data.

Note: JSONPlaceholder simulates write operations; changes are not permanently saved.

## Day 5: Collection execution and validation

Ran the complete Postman collection to validate all JSONPlaceholder requests and automated tests.

- Verified GET, POST, PUT, PATCH and DELETE requests.
- Validated status codes, response times, content types and response data.
- Confirmed collection variables work across requests.
- Reviewed test results and investigated failed assertions.

The collection is organised and ready to be imported into Postman for repeatable API testing.
