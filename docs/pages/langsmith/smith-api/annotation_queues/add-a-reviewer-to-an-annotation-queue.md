<!-- langchain-docs: Add a reviewer to an annotation queue | https://docs.langchain.com/langsmith/smith-api/annotation_queues/add-a-reviewer-to-an-annotation-queue -->

# Add a reviewer to an annotation queue

/langsmith/langsmith-platform-openapi.json post /api/v1/platform/annotation-queues/{queue_id}/reviewers
Adds a workspace member, by identity ID, to the queue's assigned reviewers. Adding someone who is already a reviewer changes nothing and still returns 201. Requires permission to update the queue. When multi-reviewer queues are on for the workspace and the queue is a single queue, the person must be an active workspace member who can update the queue and create feedback, or the request fails with 400; if the queue's reviews per item is set, the new reviewer can be given pending reviews nobody has opened (see should_redistribute).