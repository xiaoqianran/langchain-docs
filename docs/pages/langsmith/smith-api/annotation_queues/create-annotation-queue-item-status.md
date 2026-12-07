<!-- langchain-docs: Create annotation queue item status | https://docs.langchain.com/langsmith/smith-api/annotation_queues/create-annotation-queue-item-status -->

# Create annotation queue item status

/langsmith/langsmith-platform-openapi.json post /api/v1/platform/annotation-queues/items/{queue_item_id}/status
Log the caller's reviewer status for a RUN or THREAD annotation queue item. A null status re-shows the item for this reviewer. `is_archived` in the response is true when this status closed the item. Service accounts are not reviewers. A service account's `completed` closes the item only in a queue with 1 review per item and no assigned reviewers. In every other queue, only people's completions count, and a service account's `completed` returns 409 and records nothing.