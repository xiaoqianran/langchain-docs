<!-- langchain-docs: Create trajectory model rule | https://docs.langchain.com/langsmith/smith-api/run/create-trajectory-model-rule -->

# Create trajectory model rule

/langsmith/langsmith-platform-openapi.json post /api/v1/runs/rules/trajectory-models
Create a raven-1 trajectory model evaluator from its questions, and attach
it to a project to evaluate each thread's trajectory once the thread goes
idle. Each question's key becomes a feedback key. Requires an organization
admin to turn on raven-1.