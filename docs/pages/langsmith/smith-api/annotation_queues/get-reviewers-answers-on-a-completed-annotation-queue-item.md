<!-- langchain-docs: Get reviewers' answers on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/get-reviewers-answers-on-a-completed-annotation-queue-item -->

# Get reviewers' answers on a completed annotation queue item

/langsmith/langsmith-platform-openapi.json get /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/reviews
For each rubric key: whether the reviewers agreed, the final if one is set, and each reviewer's answer. Reviewers are listed in the order they completed the item. Their name and email are empty when the caller cannot see other workspace members. Returns 404 unless the item is completed.