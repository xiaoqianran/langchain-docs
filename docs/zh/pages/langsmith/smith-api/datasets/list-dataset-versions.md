<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List dataset versions | https://docs.langchain.com/langsmith/smith-api/datasets/list-dataset-versions -->

# 列出数据集版本

/langsmith/langsmith-platform-openapi.json 获取 /api/v2/datasets/{dataset_id}/versions
返回数据集版本的一页，最新的在前。版本是示例更改后数据集的状态；它的 as_of 是更改的时间，它的标签是指向它的标签。
使用相同的搜索和 example_id 将响应的 next_cursor 作为光标传递，以获取下一页。最后一页的 next_cursor 为空。
需要读取数据集的权限。