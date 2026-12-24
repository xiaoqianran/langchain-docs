<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: Fetch experiment runs for dataset examples | https://docs.langchain.com/langsmith/smith-api/datasets/fetch-experiment-runs-for-dataset-examples -->

# 获取数据集示例的实验运行

/langsmith/langsmith-platform-openapi.json 发布 /api/v2/datasets/{dataset_id}/experiment-runs
返回数据集示例的分页页面，其中包含所请求实验的运行。
响应使用规范的 `{items, next_cursor}` 信封。

`example_filter` 将页面限制为引用输出与其所有条件匹配的示例，就像运行的输出键过滤器一样匹配，例如 `{"outputs": [{"key": {"operator": "eq", "value": "shouldDelegate"}, "value": {"operator": "contains", "value": "true"}}]}`。它仅使用按示例 ID 划分的前 1000 个匹配示例。当数据集太大而无法过滤时，它返回 400；当过滤器评估时间太长时，它返回 503。

自托管部署需要 LangSmith `v0.16` 或更高版本。