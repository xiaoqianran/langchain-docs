<!-- langchain-docs: Delete a custom app | https://docs.langchain.com/langsmith/smith-api/custom-apps/delete-a-custom-app -->

# Delete a custom app

/langsmith/langsmith-platform-openapi.json delete /api/v2/custom-apps/{custom_app_id}
Deletes a custom app and its files, and removes it from any annotation queue that uses it. Deleting is idempotent: an app that is already deleted, or doesn't exist in this workspace, also returns 204.