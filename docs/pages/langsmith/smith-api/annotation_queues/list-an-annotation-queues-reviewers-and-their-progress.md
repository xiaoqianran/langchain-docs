<!-- langchain-docs: List an annotation queue's reviewers and their progress | https://docs.langchain.com/langsmith/smith-api/annotation_queues/list-an-annotation-queues-reviewers-and-their-progress -->

# List an annotation queue's reviewers and their progress

/langsmith/langsmith-platform-openapi.json get /api/v1/platform/annotation-queues/{queue_id}/reviewers
List a queue's reviewers with how many reviews each has waiting, how many they have completed, and when they last completed one. Includes everyone on the queue's roster and anyone else who has reviewed on the queue, such as people removed from the roster; is_on_roster tells them apart. name and email are left out when a reviewer cannot be looked up. Only single queues are supported, and the endpoint returns 501 unless multi-reviewer is on for the workspace.