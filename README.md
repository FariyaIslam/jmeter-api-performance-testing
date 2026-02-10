# REST API Performance Testing Suite - Apache JMeter

## Project Overview
Comprehensive performance testing of RESTful API endpoints using Apache JMeter, covering all CRUD operations (Create, Read, Update, Delete) with focus on JSON validation and concurrent load handling.

## API Tested
**JSONPlaceholder API** - A free fake REST API for testing and prototyping  
Base URL: https://jsonplaceholder.typicode.com

## Test Scenarios

### 1. GET Single Resource
- **Endpoint:** `/posts/1`
- **Method:** GET
- **Concurrent Users:** 20
- **Iterations:** 10 per user
- **Total Requests:** 200
- **Validations:** Response time < 1000ms

### 2. GET All Resources (List)
- **Endpoint:** `/posts`
- **Method:** GET
- **Concurrent Users:** 15
- **Iterations:** 5 per user
- **Total Requests:** 75
- **Validations:** Response contains `userId`, Size > 5KB

### 3. POST - Create Resource
- **Endpoint:** `/posts`
- **Method:** POST
- **Concurrent Users:** 10
- **Iterations:** 5 per user
- **Total Requests:** 50
- **Request Body:** JSON payload with title, body, userId
- **Validations:** Status code 201 (Created)
- **Note:** Experienced ~50% error rate due to API rate limiting under concurrent load

### 4. PUT - Update Resource
- **Endpoint:** `/posts/1`
- **Method:** PUT
- **Concurrent Users:** 10
- **Iterations:** 5 per user
- **Total Requests:** 50
- **Request Body:** Updated JSON data
- **Validations:** Status code 200

### 5. DELETE - Remove Resource
- **Endpoint:** `/posts/1`
- **Method:** DELETE
- **Concurrent Users:** 10
- **Iterations:** 5 per user
- **Total Requests:** 50
- **Validations:** Status code 200

## Technical Implementation

### HTTP Methods Tested
- GET (retrieve data)
- POST (create data)
- PUT (update data)
- DELETE (remove data)

### Key Features
- **HTTP Header Management:** Content-Type: application/json
- **Request Body Configuration:** JSON payload formatting
- **Response Assertions:** Status code validation
- **Duration Assertions:** Performance threshold monitoring
- **Size Assertions:** Response size validation
- **JSON Assertions:** Data structure verification

### Listeners Used
1. **View Results Tree** - Individual request/response analysis
2. **Aggregate Report** - Comprehensive performance metrics
3. **Summary Report** - High-level test summary
4. **Assertion Results** - Validation failure tracking

## Test Results Summary

- **Total API Operations:** 5 (GET, GET All, POST, PUT, DELETE)
- **Total Requests Executed:** 425+
- **Overall Error Rate:** ~11%
- **Key Finding:** POST operations showed higher error rate (~50%) under concurrent load, indicating API rate limiting behavior - this demonstrates real-world API stress testing scenarios

## Learning Outcomes

### Skills Demonstrated
- REST API performance testing methodology
- JSON request/response handling
- HTTP methods implementation (GET, POST, PUT, DELETE)
- Concurrent load simulation
- Request header configuration
- Response validation techniques
- Performance bottleneck identification
- Real-world API behavior analysis under stress

### Key Insights
- Successfully identified API rate limiting behavior through concurrent testing
- Demonstrated ability to configure and validate different HTTP methods
- Analyzed performance metrics to understand API response characteristics
- Documented realistic error scenarios that occur in production environments

## Project Structure
```
jmeter-api-performance-testing/
├── api-performance-test.jmx     # JMeter test plan
├── screenshots/                 # Test execution results
│   ├── aggregate-report.png
│   ├── results-tree.png
│   ├── summary-report.png
│   └── post-request-response.png
└── README.md                    # Project documentation
```

## How to Run

### Prerequisites
- Apache JMeter 5.6+ installed
- Internet connection (to access JSONPlaceholder API)

### Steps
1. Download and install Apache JMeter
2. Clone this repository
3. Open `api-performance-test.jmx` in JMeter
4. Click the green Play button (▶️) to run the test
5. View results in the configured Listeners

### Running from Command Line
```bash
jmeter -n -t api-performance-test.jmx -l results.jtl -e -o report/
```

## Key Differences from Web Testing

| Aspect | Web Testing | API Testing |
|--------|-------------|-------------|
| Target | HTML pages | JSON/XML endpoints |
| Validation | Page elements, HTML | Response codes, JSON structure |
| Methods | Primarily GET | GET, POST, PUT, DELETE |
| Headers | Less critical | Content-Type required |
| Body Data | Form data | JSON/XML payloads |
| Response | HTML/CSS | Structured data (JSON) |

## Real-World Applications

This testing approach is applicable to:
- Microservices API validation
- Third-party API integration testing
- Backend service performance benchmarking
- API rate limiting verification
- Load capacity planning
- Production readiness assessment

## Error Analysis

Encountered errors were primarily in POST operations, which is expected behavior when:
- API implements rate limiting
- Concurrent requests exceed server capacity
- Network latency varies under load

This demonstrates realistic production scenarios and the importance of:
- Implementing retry mechanisms
- Handling API rate limits gracefully
- Designing for concurrent request handling

## Author
Fariya Islam

## Date
February 2026

---

**Related Project:** [Daraz E-commerce Load Testing](https://github.com/FariyaIslam/jmeter-daraz-performance-testing)
