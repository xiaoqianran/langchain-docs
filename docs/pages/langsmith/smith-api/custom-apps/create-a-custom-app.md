<!-- langchain-docs: Create a custom app | https://docs.langchain.com/langsmith/smith-api/custom-apps/create-a-custom-app -->

# Create a custom app

/langsmith/langsmith-platform-openapi.json post /api/v2/custom-apps
Creates a custom app from an uploaded file bundle. The entrypoint must be one of the uploaded files. A name already used by another app in the workspace is refused with 409. On a plan limited to one app, a second app is refused with 403 and code custom_app_limit_reached.