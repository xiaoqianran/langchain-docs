<!-- langchain-docs: List dataset versions | https://docs.langchain.com/langsmith/smith-api/datasets/list-dataset-versions -->

# List dataset versions

/langsmith/langsmith-platform-openapi.json get /api/v2/datasets/{dataset_id}/versions
Returns one page of the versions of a dataset, newest first. A version is the state of the dataset after a change to its examples; its as_of is the time of that change, and its tags are the tags pointing at it.
Pass the next_cursor of a response as cursor, with the same search and example_id, to get the next page. next_cursor is null on the last page.
Requires permission to read the dataset.