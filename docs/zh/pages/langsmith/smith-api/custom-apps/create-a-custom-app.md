<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Create a custom app | https://docs.langchain.com/langsmith/smith-api/custom-apps/create-a-custom-app -->

# 创建自定义应用程序

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/custom-apps
从上传的文件包创建自定义应用程序。入口点必须是上传的文件之一。工作区中已被另一个应用程序使用的名称会被拒绝，返回 409。在仅限一个应用程序的计划中，第二个应用程序会被拒绝，返回 403 和代码 custom_app_limit_reached。