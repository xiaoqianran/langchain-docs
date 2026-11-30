<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Delete a custom app | https://docs.langchain.com/langsmith/smith-api/custom-apps/delete-a-custom-app -->

# 删除自定义应用程序

/langsmith/langsmith-platform-openapi.json 删除 /api/v2/custom-apps/{custom_app_id}
删除自定义应用程序及其文件，并将其从使用它的任何注释队列中删除。删除是幂等的：已删除的应用程序或此工作区中不存在的应用程序也会返回 204。