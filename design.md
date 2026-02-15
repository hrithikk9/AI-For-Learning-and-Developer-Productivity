# Design Document

## Overview

The AI-Driven Learning and Developer Productivity Platform is a serverless application built on AWS that provides intelligent code analysis and personalized learning recommendations. The system uses a microservices architecture with AWS Lambda functions handling distinct business capabilities, Amazon Bedrock (Claude AI) for intelligent analysis, and DynamoDB for scalable data storage.

The platform serves two primary user personas:
- **Students**: Learning programming fundamentals and seeking guidance on best practices
- **Developers**: Improving code quality and identifying security vulnerabilities

The system processes code submissions through AI analysis pipelines, tracks learning progress over time, and generates personalized skill improvement recommendations based on historical patterns.

## Architecture

### High-Level Architecture

The platform follows a serverless, event-driven architecture with clear separation of concerns:

```
User → API Gateway → Lambda Functions → {Bedrock, DynamoDB, S3} → Response
                                    ↓
                              CloudWatch Logs
```

### Component Layers

1. **Presentation Layer**: Web/mobile clients (React frontend hosted on Amplify)
2. **API Layer**: AWS API Gateway (REST API with CORS support)
3. **Business Logic Layer**: AWS Lambda functions (Python 3.9)
4. **AI/ML Layer**: Amazon Bedrock (Claude 3.5 Sonnet)
5. **Data Layer**: DynamoDB (NoSQL) + S3 (object storage)
6. **Authentication Layer**: Amazon Cognito (user pools)
7. **Monitoring Layer**: CloudWatch (logs and metrics)

### Deployment Architecture

- **Region**: us-east-1 (primary)
- **Compute**: AWS Lambda (serverless, auto-scaling)
- **Storage**: DynamoDB (on-demand billing), S3 (versioned buckets)
- **Networking**: API Gateway (public endpoints with CORS)
- **Security**: IAM roles (least privilege), Cognito (authentication)

## Components and Interfaces

### 1. API Gateway

**Responsibility**: Route HTTP requests to appropriate Lambda functions

**Endpoints**:
- `POST /code-review` → CodeReviewFunction
- `POST /bug-detection` → BugDetectionFunction  
- `POST /progress/{user_id}` → ProgressTrackingFunction (create activity)
- `GET /progress/{user_id}?range={week|month|all}` → ProgressTrackingFunction (retrieve)
- `GET /skill-gaps/{user_id}` → SkillGapAnalysisFunction

**Configuration**:
- Stage: `prod`
- Authorization: None (Cognito integration optional for future)
- CORS: Enabled for all origins
- Integration: AWS_PROXY (Lambda proxy integration)

### 2. Code Review Lambda Function

**Responsibility**: Analyze code quality and provide improvement suggestions

**Input**:
```json
{
  "user_id": "string (UUID)",
  "code": "string (source code)",
  "language": "string (python|javascript|java|etc)",
  "filename": "string (optional)"
}
```

**Output**:
```json
{
  "submission_id": "string (UUID)",
  "review": {
    "quality_score": "number (1-10)",
    "summary": "string",
    "strengths": ["string"],
    "issues": [
      {
        "type": "string",
        "severity": "string (high|medium|low)",
        "description": "string",
        "line": "number"
      }
    ],
    "suggestions": ["string"],
    "learning_points": ["string"]
  },
  "timestamp": "string (ISO 8601)"
}
```

**Processing Flow**:
1. Validate input (user_id and code required)
2. Generate unique submission_id
3. Store code in S3 at `submissions/{user_id}/{submission_id}/{filename}`
4. Construct prompt for Claude with code and language context
5. Invoke Bedrock with Claude 3.5 Sonnet model
6. Parse JSON response from Claude (with fallback for malformed responses)
7. Store submission and review in CodeSubmissions table
8. Return review to client

**Error Handling**:
- 400: Missing required fields
- 500: S3 failure, Bedrock failure, DynamoDB failure

### 3. Bug Detection Lambda Function

**Responsibility**: Identify bugs, security vulnerabilities, and performance issues

**Input**:
```json
{
  "user_id": "string (UUID)",
  "code": "string (source code)",
  "language": "string",
  "filename": "string (optional)"
}
```

**Output**:
```json
{
  "submission_id": "string (UUID)",
  "analysis": {
    "severity": "string (critical|high|medium|low|none)",
    "bugs": [
      {
        "type": "string",
        "severity": "string",
        "line": "number",
        "description": "string",
        "fix": "string",
        "learning": "string"
      }
    ],
    "security_issues": [
      {
        "type": "string",
        "severity": "string",
        "line": "number",
        "description": "string",
        "fix": "string",
        "cwe_id": "string (optional)"
      }
    ],
    "performance_issues": [
      {
        "type": "string",
        "severity": "string",
        "line": "number",
        "description": "string",
        "suggestion": "string"
      }
    ],
    "summary": "string",
    "risk_score": "number (0-100)"
  },
  "stats": {
    "total_issues": "number",
    "critical_issues": "number"
  },
  "timestamp": "string (ISO 8601)"
}
```

**Processing Flow**:
1. Validate input
2. Generate submission_id
3. Store code in S3 at `bug-detection/{user_id}/{submission_id}/{filename}`
4. Construct detailed prompt for Claude requesting bug, security, and performance analysis
5. Invoke Bedrock
6. Parse JSON response
7. Calculate statistics (total_issues, critical_issues)
8. Store submission and analysis in CodeSubmissions table with type="bug_detection"
9. Return analysis with statistics

### 4. Progress Tracking Lambda Function

**Responsibility**: Record and retrieve user learning activities

**Input (POST)**:
```json
{
  "user_id": "string (UUID)",
  "activity_type": "string (code_submission|tutorial_completed|exercise_completed)",
  "topic": "string",
  "duration_minutes": "number",
  "score": "number (optional)"
}
```

**Input (GET)**:
- Path parameter: `user_id`
- Query parameter: `range` (week|month|all)

**Output (GET)**:
```json
{
  "user_id": "string",
  "time_range": "string",
  "summary": {
    "total_activities": "number",
    "total_time_minutes": "number",
    "total_time_hours": "number",
    "avg_quality_score": "number",
    "submissions_count": "number"
  },
  "topics": {
    "topic_name": {
      "count": "number",
      "total_time": "number",
      "avg_score": "number (nullable)"
    }
  },
  "recent_activities": [
    {
      "timestamp": "string",
      "activity_type": "string",
      "topic": "string",
      "duration_minutes": "number",
      "score": "number (nullable)"
    }
  ],
  "recent_submissions": [
    {
      "submission_id": "string",
      "timestamp": "string",
      "language": "string",
      "type": "string",
      "quality_score": "number"
    }
  ]
}
```

**Processing Flow (POST)**:
1. Validate user_id and activity_type
2. Generate progress_id as `{user_id}#{timestamp}`
3. Store activity in LearningProgress table
4. Return success with progress_id

**Processing Flow (GET)**:
1. Validate user_id
2. Calculate time threshold based on range parameter
3. Query LearningProgress table using UserTimestampIndex
4. Query CodeSubmissions table using UserTimestampIndex
5. Calculate aggregate statistics (total time, activity counts, average scores)
6. Group activities by topic
7. Sort and limit recent activities and submissions
8. Return comprehensive progress data

### 5. Skill Gap Analysis Lambda Function

**Responsibility**: Generate personalized skill assessments and learning recommendations

**Input**:
- Path parameter: `user_id`

**Output**:
```json
{
  "user_id": "string",
  "analyzed_at": "string (ISO 8601)",
  "data_points": "number",
  "overall_level": "string (beginner|intermediate|advanced)",
  "overall_score": "number (0-100)",
  "strengths": [
    {
      "skill": "string",
      "description": "string"
    }
  ],
  "skill_gaps": [
    {
      "skill": "string",
      "severity": "string (critical|high|medium|low)",
      "description": "string",
      "impact": "string",
      "priority": "number (1-10)"
    }
  ],
  "recommendations": [
    {
      "title": "string",
      "description": "string",
      "resources": ["string"],
      "estimated_time": "string",
      "priority": "string (high|medium|low)"
    }
  ],
  "learning_path": [
    {
      "step": "number",
      "focus": "string",
      "duration": "string"
    }
  ],
  "summary": "string"
}
```

**Processing Flow**:
1. Validate user_id
2. Query CodeSubmissions table for user's submissions (last 30 days)
3. Query LearningProgress table for user's activities (last 30 days)
4. Extract patterns:
   - Programming languages used (frequency count)
   - Average quality scores
   - Common issue types (frequency count)
   - Topics studied (frequency count)
   - Total learning time
5. Construct comprehensive prompt for Claude with user data summary
6. Invoke Bedrock for skill gap analysis
7. Parse JSON response
8. Add metadata (user_id, analyzed_at, data_points)
9. Store analysis in SkillGaps table with analysis_id=`{user_id}#{timestamp}`
10. Return analysis to client

**Special Case**: If user has no submissions or activities, return message indicating insufficient data without invoking Bedrock

### 6. Bedrock Integration Module

**Responsibility**: Provide consistent interface to Amazon Bedrock Claude model

**Model Configuration**:
- Model ID: `anthropic.claude-3-5-sonnet-20241022-v2:0`
- Anthropic Version: `bedrock-2023-05-31`
- Content Type: `application/json`
- Accept: `application/json`

**Request Format**:
```json
{
  "anthropic_version": "bedrock-2023-05-31",
  "max_tokens": "number (2000-3000)",
  "messages": [
    {
      "role": "user",
      "content": "string (prompt)"
    }
  ]
}
```

**Response Parsing**:
1. Extract `content[0].text` from response body
2. Locate JSON object within text (find first `{` and last `}`)
3. Parse JSON
4. If parsing fails, use fallback structure with default values

**Prompt Engineering Patterns**:
- **Code Review**: Request structured output with quality_score, summary, strengths, issues, suggestions, learning_points
- **Bug Detection**: Request structured output with severity, bugs, security_issues, performance_issues, summary, risk_score
- **Skill Analysis**: Provide user data summary and request overall_level, overall_score, strengths, skill_gaps, recommendations, learning_path, summary

## Data Models

### DynamoDB Tables

#### 1. Users Table

**Purpose**: Store user profiles and account information

**Schema**:
```
Partition Key: user_id (String)
```

**Attributes**:
- `user_id`: String (Cognito UUID)
- `email`: String
- `name`: String
- `role`: String (student|developer)
- `created_at`: String (ISO 8601)
- `last_login`: String (ISO 8601)
- `preferences`: Map
  - `language`: String
  - `learning_goals`: List<String>
  - `notification_settings`: Map
- `stats`: Map
  - `total_submissions`: Number
  - `avg_quality_score`: Number
  - `total_learning_hours`: Number

**Access Patterns**:
- Get user by user_id (primary key lookup)

#### 2. CodeSubmissions Table

**Purpose**: Store all code submissions with reviews and bug analyses

**Schema**:
```
Partition Key: submission_id (String)
GSI 1: UserTimestampIndex
  - Partition Key: user_id (String)
  - Sort Key: timestamp (String)
GSI 2: TypeTimestampIndex
  - Partition Key: type (String)
  - Sort Key: timestamp (String)
```

**Attributes**:
- `submission_id`: String (UUID)
- `user_id`: String
- `timestamp`: String (ISO 8601)
- `type`: String (code_review|bug_detection)
- `language`: String
- `filename`: String
- `s3_key`: String
- `review`: Map (for code_review type)
  - `quality_score`: Number (1-10)
  - `summary`: String
  - `strengths`: List<String>
  - `issues`: List<Map>
  - `suggestions`: List<String>
  - `learning_points`: List<String>
- `quality_score`: Number (denormalized)
- `analysis`: Map (for bug_detection type)
  - `severity`: String
  - `bugs`: List<Map>
  - `security_issues`: List<Map>
  - `performance_issues`: List<Map>
  - `summary`: String
  - `risk_score`: Number
- `risk_score`: Number (denormalized)
- `total_issues`: Number
- `critical_issues`: Number

**Access Patterns**:
- Get submission by submission_id (primary key)
- Get all submissions for user sorted by time (UserTimestampIndex)
- Get all code reviews or bug detections globally (TypeTimestampIndex)

#### 3. LearningProgress Table

**Purpose**: Track all learning activities and time spent

**Schema**:
```
Partition Key: progress_id (String, format: user_id#timestamp)
GSI 1: UserTimestampIndex
  - Partition Key: user_id (String)
  - Sort Key: timestamp (String)
```

**Attributes**:
- `progress_id`: String (user_id#timestamp)
- `user_id`: String
- `timestamp`: String (ISO 8601)
- `activity_type`: String (code_submission|tutorial_completed|exercise_completed)
- `topic`: String
- `duration_minutes`: Number
- `score`: Number (optional)
- `metadata`: Map (optional)

**Access Patterns**:
- Get all activities for user sorted by time (UserTimestampIndex)
- Get activities for user within time range (UserTimestampIndex with range condition)

#### 4. SkillGaps Table

**Purpose**: Store AI-generated skill gap analyses and recommendations

**Schema**:
```
Partition Key: analysis_id (String, format: user_id#timestamp)
GSI 1: UserTimestampIndex
  - Partition Key: user_id (String)
  - Sort Key: timestamp (String)
```

**Attributes**:
- `analysis_id`: String (user_id#timestamp)
- `user_id`: String
- `timestamp`: String (ISO 8601)
- `overall_level`: String (beginner|intermediate|advanced)
- `overall_score`: Number (0-100)
- `strengths`: List<Map>
- `skill_gaps`: List<Map>
- `recommendations`: List<Map>
- `learning_path`: List<Map>
- `summary`: String
- `data_points`: Number

**Access Patterns**:
- Get latest analysis for user (UserTimestampIndex, descending sort, limit 1)
- Get historical analyses for user (UserTimestampIndex)

### S3 Bucket Structure

**Bucket Name**: `ai-learning-platform-code-{timestamp}`

**Directory Structure**:
```
submissions/{user_id}/{submission_id}/{filename}
bug-detection/{user_id}/{submission_id}/{filename}
```

**Configuration**:
- Versioning: Enabled
- CORS: Enabled for web access
- Encryption: Server-side encryption (SSE-S3)

### IAM Roles and Permissions

**Lambda Execution Role**: `ai-learning-lambda-role`

**Permissions**:
- CloudWatch Logs: CreateLogGroup, CreateLogStream, PutLogEvents
- DynamoDB: PutItem, GetItem, Query, Scan, UpdateItem (on all tables and indexes)
- S3: PutObject, GetObject (on code bucket)
- Bedrock: InvokeModel (all models)

**Trust Policy**: Allow lambda.amazonaws.com to assume role


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: User Registration Creates Complete Profile

*For any* valid email and password combination, when a user registers, the system should create a new account in Cognito and store complete user profile data (user_id, email, name, role, preferences, stats) in the Users DynamoDB table.

**Validates: Requirements 1.1, 1.5**

### Property 2: Valid Credentials Return Authentication Token

*For any* user with valid credentials, when they log in, the system should authenticate via Cognito and return an access token that can be used for subsequent authenticated requests.

**Validates: Requirements 1.2**

### Property 3: Invalid Credentials Rejected Securely

*For any* login attempt with invalid credentials, the system should reject the authentication and return an error message without revealing whether the username or password was incorrect.

**Validates: Requirements 1.3**

### Property 4: Expired Sessions Require Re-authentication

*For any* request with an expired session token, the system should reject the request and require re-authentication before allowing access to protected resources.

**Validates: Requirements 1.4**

### Property 5: Valid Requests Accepted Across All Endpoints

*For any* valid API request (code review, bug detection, or progress tracking) with all required fields present, the system should accept the request and return a successful response (status code 200) with the expected data structure.

**Validates: Requirements 2.1, 3.1, 4.1**

### Property 6: Missing Required Fields Return 400 Error

*For any* API request missing required fields (user_id, code, or activity_type), the system should reject the request and return a 400 status code with a JSON error message describing the missing field.

**Validates: Requirements 2.7, 3.8, 4.10, 8.6, 8.7**

### Property 7: Unique ID Generation for All Submissions

*For any* submission (code review, bug detection, or progress activity), the system should generate a unique ID (submission_id or progress_id) such that no two submissions share the same ID.

**Validates: Requirements 2.2, 3.2, 4.2**

### Property 8: Code Stored in Correct S3 Path

*For any* code submission, the system should store the code in S3 at the correct path: submissions/{user_id}/{submission_id}/ for code reviews and bug-detection/{user_id}/{submission_id}/ for bug detection.

**Validates: Requirements 2.2, 3.2**

### Property 9: Bedrock Invoked with Correct Model Configuration

*For any* AI analysis request (code review, bug detection, or skill gap), the system should invoke Bedrock with the Claude 3.5 Sonnet model using the correct model ID (anthropic.claude-3-5-sonnet-20241022-v2:0) and anthropic_version (bedrock-2023-05-31).

**Validates: Requirements 2.3, 3.3, 5.3, 9.1, 9.6**

### Property 10: Bedrock Responses Parsed with Fallback

*For any* Bedrock response (code review, bug detection, or skill analysis), the system should attempt to parse JSON from the response text, and if parsing fails, should use a fallback data structure with default values rather than crashing.

**Validates: Requirements 2.4, 3.4, 5.4, 8.3, 9.7**

### Property 11: Complete Data Persisted to DynamoDB

*For any* completed analysis (code review, bug detection, progress activity, or skill gap), the system should store the complete data in the appropriate DynamoDB table with all required fields.

**Validates: Requirements 2.5, 3.6, 4.2, 5.5**

### Property 12: Response Includes Required Metadata

*For any* successful analysis response, the system should return the stored record's ID (submission_id, progress_id, or analysis_id) and timestamp to the caller.

**Validates: Requirements 2.6, 3.7, 5.6**

### Property 13: Bug Analysis Statistics Calculated Correctly

*For any* bug analysis, the calculated total_issues should equal the sum of bugs, security_issues, and performance_issues counts, and critical_issues should equal the count of items with severity="critical".

**Validates: Requirements 3.5**

### Property 14: Progress Data Retrieved from 30-Day Window

*For any* skill gap analysis request, the system should retrieve the user's submissions and activities from the past 30 days only.

**Validates: Requirements 5.1**

### Property 15: Skill Analysis Patterns Extracted Completely

*For any* skill gap analysis with user data, the system should extract all required patterns: programming languages used (with frequency counts), average quality scores, common issue types (with frequency counts), and topics studied (with frequency counts).

**Validates: Requirements 5.2**

### Property 16: Progress Query Time Filtering Applied Correctly

*For any* progress query with time_range parameter, the system should return only activities within the specified time window: 7 days for "week", 30 days for "month", or all data for "all".

**Validates: Requirements 4.7, 4.8, 4.9**

### Property 17: Progress Statistics Aggregated Accurately

*For any* progress query response, the calculated summary statistics (total_activities, total_time_minutes, total_time_hours, avg_quality_score, submissions_count) should accurately reflect the aggregation of all returned activities and submissions.

**Validates: Requirements 4.4, 4.5**

### Property 18: Progress Response Sorted and Limited Correctly

*For any* progress query response, recent_activities should contain at most 10 items and recent_submissions should contain at most 5 items, both sorted by timestamp in descending order (most recent first).

**Validates: Requirements 4.6**

### Property 19: AWS Service Failures Return 500 with Logging

*For any* AWS service failure (Bedrock, DynamoDB, or S3), the system should log the error to CloudWatch, return a 500 status code, and include a JSON response with an error field containing a descriptive message.

**Validates: Requirements 2.8, 3.9, 5.8, 8.1, 8.2, 8.4, 8.5, 8.8**

### Property 20: CORS Headers Included in All Responses

*For any* API response from any endpoint, the response headers should include "Access-Control-Allow-Origin: *" to enable cross-origin requests.

**Validates: Requirements 7.8**

### Property 21: All Responses Return Valid JSON

*For any* API response from any endpoint, the response body should be valid JSON that can be parsed without errors.

**Validates: Requirements 7.9**

### Property 22: API Requests Routed to Correct Lambda

*For any* API Gateway request, the system should route it to the appropriate Lambda function based on the endpoint path and return a response with the appropriate HTTP status code (200, 400, 500).

**Validates: Requirements 7.6, 7.7**

### Property 23: Bedrock Prompts Request Structured Output

*For any* Bedrock invocation, the prompt should explicitly request structured JSON output with specific fields appropriate to the analysis type: quality_score and summary for code review, severity and bugs for bug detection, overall_level and skill_gaps for skill analysis.

**Validates: Requirements 9.2, 9.3**

### Property 24: Bedrock Token Limits Set Appropriately

*For any* Bedrock invocation, the max_tokens parameter should be set appropriately: 2000 for code review, 3000 for bug detection and skill analysis.

**Validates: Requirements 9.5**

### Property 25: Skill Analysis Includes User Data Summary

*For any* skill gap analysis Bedrock invocation, the prompt should include a summary of user data containing submission counts, average quality scores, common issues, and topics studied.

**Validates: Requirements 9.4**

### Property 26: Configuration Read from Environment Variables

*For any* Lambda function execution, configuration values (table names, bucket names, model IDs) should be read from environment variables rather than hardcoded in the code.

**Validates: Requirements 10.6**

### Property 27: User ID Validated Before Processing

*For any* API request requiring user_id, the system should validate that user_id is present and non-empty before processing the request.

**Validates: Requirements 10.7**

### Property 28: Timestamps Use ISO 8601 Format

*For any* timestamp stored in DynamoDB or returned in API responses, the timestamp should be in ISO 8601 format (YYYY-MM-DDTHH:MM:SS.sssZ) to ensure consistent sorting and parsing.

**Validates: Requirements 6.6**

### Property 29: User Queries Use GSI Not Table Scans

*For any* query retrieving user-specific data sorted by time, the system should use the UserTimestampIndex Global Secondary Index rather than scanning the entire table.

**Validates: Requirements 4.3, 6.2**

### Property 30: Denormalized Fields Stored for Quick Access

*For any* code submission stored in DynamoDB, the record should include denormalized fields (quality_score for reviews, risk_score for bug detection) in addition to the nested review/analysis objects.

**Validates: Requirements 6.3**

## Error Handling

### Error Categories

1. **Client Errors (4xx)**
   - 400 Bad Request: Missing required fields, invalid input format
   - 401 Unauthorized: Invalid or expired authentication token
   - 404 Not Found: Resource does not exist

2. **Server Errors (5xx)**
   - 500 Internal Server Error: AWS service failures, unexpected exceptions
   - 503 Service Unavailable: Bedrock rate limiting or temporary unavailability

### Error Response Format

All error responses follow a consistent JSON structure:

```json
{
  "error": "Descriptive error message",
  "statusCode": 400,
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

### Error Handling Strategies

1. **Input Validation**: Validate all required fields at the beginning of Lambda function execution
2. **Graceful Degradation**: Use fallback structures when Bedrock returns malformed JSON
3. **Retry Logic**: Implement exponential backoff for transient AWS service failures
4. **Logging**: Log all errors to CloudWatch with full context (user_id, request_id, stack trace)
5. **User-Friendly Messages**: Return descriptive error messages without exposing internal implementation details

### Specific Error Scenarios

**Bedrock Invocation Failures**:
- Timeout: Return 500 with message "AI analysis timed out, please try again"
- Rate Limiting: Return 503 with message "Service temporarily unavailable due to high demand"
- Invalid Model: Return 500 with message "AI service configuration error"

**DynamoDB Failures**:
- ProvisionedThroughputExceededException: Retry with exponential backoff
- ResourceNotFoundException: Return 404 with message "Resource not found"
- ValidationException: Return 400 with message describing validation failure

**S3 Failures**:
- NoSuchBucket: Return 500 with message "Storage service configuration error"
- AccessDenied: Return 500 with message "Storage access error"
- EntityTooLarge: Return 400 with message "Code file too large (max 5MB)"

## Testing Strategy

### Dual Testing Approach

The platform requires both unit testing and property-based testing for comprehensive coverage. These approaches are complementary and both are necessary:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
- Test specific code review scenarios (Python function with syntax error, JavaScript class with security issue)
- Test specific bug patterns (SQL injection detection, XSS vulnerability identification)
- Test edge cases (empty code submission, extremely long code, special Unicode characters)
- Test error conditions (missing required fields, malformed JSON, AWS service timeouts)
- Test integration points between components (API Gateway → Lambda → Bedrock)

**Property Tests**: Verify universal properties across all inputs
- Avoid writing too many unit tests - property-based tests handle covering lots of inputs
- Focus on universal behaviors that should hold for all valid inputs
- Test that all valid submissions are accepted (Property 5)
- Test that all invalid submissions are rejected (Property 6)
- Test that all submissions get unique IDs (Property 7)
- Test that all responses include CORS headers (Property 20)
- Test that all timestamps are ISO 8601 format (Property 28)
- Test that statistics calculations are always accurate (Property 13, 17)

### Property-Based Testing Configuration

**Testing Library**: Use `hypothesis` for Python Lambda functions

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Generate random valid and invalid inputs using Hypothesis strategies
- Use strategies for generating user_ids (UUIDs), code samples (text), timestamps (datetimes), etc.
- Configure shrinking to find minimal failing examples

**Test Tagging**:
Each property test must reference its design document property using this format:

```python
@given(user_id=st.uuids(), code=st.text(min_size=1), language=st.sampled_from(['python', 'javascript', 'java']))
@settings(max_examples=100)
def test_valid_request_acceptance(user_id, code, language):
    """
    Feature: ai-learning-platform, Property 5: Valid Requests Accepted Across All Endpoints
    For any valid API request with all required fields, the system should accept and return 200.
    """
    # Test implementation
    response = submit_code_review(user_id=str(user_id), code=code, language=language)
    assert response['statusCode'] == 200
    assert 'submission_id' in response['body']
```

**Example Property Tests**:

```python
# Property 7: Unique ID Generation
@given(submissions=st.lists(st.tuples(st.uuids(), st.text(min_size=1)), min_size=2, max_size=100))
@settings(max_examples=100)
def test_unique_submission_ids(submissions):
    """
    Feature: ai-learning-platform, Property 7: Unique ID Generation for All Submissions
    For any set of submissions, all generated IDs should be unique.
    """
    submission_ids = [submit_code_review(user_id=str(uid), code=code)['submission_id'] 
                      for uid, code in submissions]
    assert len(submission_ids) == len(set(submission_ids))

# Property 13: Bug Analysis Statistics
@given(bugs=st.lists(st.builds(Bug, severity=st.sampled_from(['critical', 'high', 'medium', 'low']))),
       security_issues=st.lists(st.builds(SecurityIssue, severity=st.sampled_from(['critical', 'high', 'medium', 'low']))),
       performance_issues=st.lists(st.builds(PerformanceIssue)))
@settings(max_examples=100)
def test_bug_statistics_calculation(bugs, security_issues, performance_issues):
    """
    Feature: ai-learning-platform, Property 13: Bug Analysis Statistics Calculated Correctly
    For any bug analysis, total_issues should equal sum of all issue types.
    """
    analysis = create_bug_analysis(bugs, security_issues, performance_issues)
    expected_total = len(bugs) + len(security_issues) + len(performance_issues)
    assert analysis['total_issues'] == expected_total
    
    expected_critical = sum(1 for issue in bugs + security_issues if issue.severity == 'critical')
    assert analysis['critical_issues'] == expected_critical
```

### Integration Testing

**API Gateway Integration**:
- Test all endpoint routes (/code-review, /bug-detection, /progress, /skill-gaps)
- Test request/response transformations and Lambda proxy integration
- Test CORS preflight requests (OPTIONS method)
- Test error responses for various failure scenarios
- Verify routing to correct Lambda functions (Property 22)

**Bedrock Integration**:
- Test prompt construction for each analysis type (code review, bug detection, skill analysis)
- Test response parsing with various Claude output formats (valid JSON, JSON in text, malformed)
- Test fallback behavior for malformed responses (Property 10)
- Mock Bedrock for unit tests using moto or similar
- Use real Bedrock for integration tests in test environment

**DynamoDB Integration**:
- Test all CRUD operations on each table (Users, CodeSubmissions, LearningProgress, SkillGaps)
- Test GSI queries with various time ranges (Property 29)
- Test pagination for large result sets
- Test denormalized field storage (Property 30)
- Use DynamoDB Local for unit tests, real DynamoDB for integration tests

**S3 Integration**:
- Test file upload with various code sizes (1 byte to 5MB)
- Test file retrieval and versioning
- Test path construction (submissions/ vs bug-detection/) (Property 8)
- Use LocalStack or moto for unit tests, real S3 for integration tests

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage for all Lambda functions
- **Property Test Coverage**: All 30 correctness properties implemented as property-based tests
- **Integration Test Coverage**: All API endpoints and AWS service integrations tested
- **End-to-End Test Coverage**: Complete user workflows tested:
  - User registration → authentication → code submission → review retrieval
  - Code submission → bug detection → progress tracking → skill gap analysis

### Testing Best Practices

1. **Isolate External Dependencies**: Mock AWS services (Bedrock, DynamoDB, S3) in unit tests using moto or similar libraries
2. **Use Test Fixtures**: Create reusable test data for common scenarios (sample code, user profiles, mock Bedrock responses)
3. **Test Error Paths**: Ensure all error handling is thoroughly tested (Property 19 for service failures)
4. **Validate Response Schemas**: Use JSON schema validation for all API responses (Property 21)
5. **Performance Testing**: Test Lambda cold start times and execution duration under load
6. **Security Testing**: Test input sanitization, SQL injection prevention, XSS prevention
7. **Load Testing**: Test system behavior under high request volume using tools like Locust or Artillery
8. **Property Test Shrinking**: When property tests fail, use Hypothesis shrinking to find minimal failing examples
9. **Test Data Generation**: Use Hypothesis strategies to generate realistic test data (valid code samples, realistic user behaviors)
10. **Continuous Integration**: Run all tests (unit, property, integration) in CI/CD pipeline before deployment
