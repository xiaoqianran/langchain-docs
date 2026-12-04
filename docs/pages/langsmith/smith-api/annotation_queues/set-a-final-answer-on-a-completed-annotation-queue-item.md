<!-- langchain-docs: Set a final answer on a completed annotation queue item | https://docs.langchain.com/langsmith/smith-api/annotation_queues/set-a-final-answer-on-a-completed-annotation-queue-item -->

# Set a final answer on a completed annotation queue item

/langsmith/langsmith-platform-openapi.json put /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/finals/{key}
Set the answer downstream uses for one rubric key when the item's reviewers disagreed. A key that already has a final can be changed even after reviewers come to agree. Multi-select keys take a list of category labels in values. final_set_by is empty for API key callers. The final is also saved as feedback with the key {key}.final, on the item's run or its thread's latest run.