<!-- langchain-docs: machine-translated zh-CN from English source -->

<!-- langchain-docs: List annotation queue items | https://docs.langchain.com/langsmith/smith-api/annotation_queues/list-annotation-queue-items -->

# 列出注释队列项

/langsmith/langsmith-platform-openapi.json 获取 /api/v1/platform/annotation-queues/{queue_id}/items
在单个注释队列中列出一个审阅状态部分的 RUN 和 THREAD 项目，并使用不透明的光标分页。可选的 item_type=RUN|THREAD 过滤页面。可选的 min_start_time/max_start_time 绑定项目的跟踪开始时间；设置任一边界时，将排除没有开始时间的项目。 Direction=backward 返回提供的光标之前的页面，或者在未给出光标时返回列表的最后一页。页面中的项目始终按列表顺序排列；使用 previous_cursor 继续向后移动。 next_cursor 标记页面结束；使用 Direction=forward 传递它以获取其后面的页面。 SDK自动分页会根据您的原始方向发送next_cursor，因此要向后分页，每页调用一次list并传递previous_cursor。 open、 waiting_on_others 和 need_my_review 列出最旧的第一个； need_others_review 和 archived 列表中最新的排在最前面，因此它们的最后一页包含最旧的项目。响应仅包含项目元数据，不包含扩展的运行或线程有效负载。 status=open 返回队列中每个打开的项目，最旧的在前，无论它在等待谁。统计数据us=waiting_on_others 返回调用者的needs_my_review 之外的活动项目，最早的在前，包括仅处理给其他审阅者的项目。 status=archived 返回已满足队列审核要求的项目，而不仅仅是调用者亲自标记为已完成的项目。