<!-- langchain-docs: Get annotation queue item placement | https://docs.langchain.com/langsmith/smith-api/annotation_queues/get-annotation-queue-item-placement -->

# Get annotation queue item placement

/langsmith/langsmith-platform-openapi.json get /api/v1/platform/annotation-queues/{queue_id}/items/{item_id}/placement
Resolve a RUN or THREAD item to its current review section and zero-based position for deep linking. An active item outside the caller's needs_my_review and needs_others_review, such as one dealt only to other reviewers, resolves to waiting_on_others. The returned cursor counts RUN and THREAD items together, so it is only valid for a list request with no item_type or start-time filter.