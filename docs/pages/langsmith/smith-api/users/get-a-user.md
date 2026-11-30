<!-- langchain-docs: Get a user | https://docs.langchain.com/langsmith/smith-api/users/get-a-user -->

# Get a user

/langsmith/langsmith-platform-openapi.json get /api/v1/platform/sessions/{session_id}/users/{user_id}
Returns one user of your application and its traits in a tracing project. URL-encode `user_id` in the path, but send a `/` in it as is, not as `%2F`. A user ID with a `.` or `..` part, `//`, or a leading `/` cannot be used in the path: proxies rewrite it to a different path.