<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Update a custom app | https://docs.langchain.com/langsmith/smith-api/custom-apps/update-a-custom-app -->

# 更新自定义应用程序

/langsmith/langsmith-platform-openapi.json 补丁 /api/v2/custom-apps/{custom_app_id}
重命名应用程序、更改其入口点或发布新包。发送文件会替换整个捆绑包：新版本会立即向每个查看者上线，并且不会保留以前的版本。没有文件的请求（例如重命名）不会发布。文件在发送时必须包含入口点。如果没有文件，更改的入口点必须命名当前包中的文件。同一工作区中的另一个应用程序或与组织共享的应用程序的另一个组织范围内的应用程序已使用的新名称将被拒绝，并返回 409，就像与同一应用程序的另一个更新竞争的更新一样。在仅限一个应用程序的计划中，当组织已部署应用程序时，将文件发布到从未部署的应用程序会被拒绝，并显示 403 和代码 custom_app_limit_reached。