<!-- langchain-docs: Delete annotation queue items | https://docs.langchain.com/langsmith/smith-api/annotation_queues/delete-annotation-queue-items -->

# Delete annotation queue items

/langsmith/langsmith-platform-openapi.json post /api/v1/platform/annotation-queues/{queue_id}/items/delete
Remove RUN or THREAD items from a single annotation queue by item ID, or remove RUN items by run ID. Provide item_ids or run_ids, not both. Both active and completed items can be removed. With run_ids, every item of each run is removed.