<!-- langchain-docs: Edit your answer on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/edit-your-answer-on-a-completed-annotation-queue-item -->

# Edit your answer on a completed annotation queue item

/langsmith/langsmith-platform-openapi.json put /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/reviews/{key}
Replace your own answer on one rubric key and update the item's agreement. Only a reviewer who completed the item can edit their answer. Multi-select keys take a list of category labels in values; free-text keys take text in value. An empty body clears your answer.