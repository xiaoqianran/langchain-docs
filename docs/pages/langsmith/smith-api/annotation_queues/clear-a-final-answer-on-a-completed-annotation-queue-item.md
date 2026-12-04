<!-- langchain-docs: Clear a final answer on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/clear-a-final-answer-on-a-completed-annotation-queue-item -->

# Clear a final answer on a completed annotation queue item

/langsmith/langsmith-platform-openapi.json delete /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/finals/{key}
Remove the final for one rubric key. The key's answer goes back to the reviewers' majority, or null when they disagreed. Clearing a key that has no final succeeds. Also deletes the item's {key}.final feedback.