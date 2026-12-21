<!-- langchain-docs: Remove a reviewer from an annotation queue | https://docs.langchain.com/langsmith/smith-api/annotation_queues/remove-a-reviewer-from-an-annotation-queue -->

# Remove a reviewer from an annotation queue

/langsmith/langsmith-platform-openapi.json delete /api/v1/platform/annotation-queues/{queue_id}/reviewers/{identity_id}
Removes a person, by identity ID, from the queue's assigned reviewers. Removing someone who is not a reviewer changes nothing and still returns 204. Requires permission to update the queue. When multi-reviewer queues are on for the workspace and the queue is a single queue, their unfinished reviews go to the remaining reviewers, and the request fails with 400 if it would leave fewer reviewers than the queue's reviews per item.