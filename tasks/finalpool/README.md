# Final pool of implemented tasks

Collected from the Notion **Task Tracker** -> **Task Status Table** database.
Every task below is marked `implemented` in Notion. Tasks marked `implementing` are excluded.

Total: 54 tasks, 268 files. Each task directory is an unchanged copy of the source task on the developer branch.

| Task | Implementor | Source branch | Source path |
| --- | --- | --- | --- |
| activity-logger | lueyang-dev | `lueyang-dev` | `tasks/lueyang/activity-logger` |
| alert-system | yuzhen-dev | `yuzhen-dev` | `tasks/yuzhen/alert-system` |
| asset-optimizer | yuxuan-dev | `yuxuan-dev` | `tasks/yuxuan/asset-optimizer` |
| backup-utility | xiaochen_dev | `xiaochen_dev` | `tasks/xiaochen/backup-utility` |
| blog-engine | gyy | `gyy` | `tasks/gyy/blog-engine` |
| booking-system | junteng_dev | `junteng_dev` | `tasks/junteng/booking-system` |
| calendar-sync | junteng_dev | `junteng_dev` | `tasks/junteng/calendar-sync` |
| canvas-automation | ruige | `ruige` | `tasks/ruige/canvas-automation` |
| canvas-grade-automation | jl_dev | `jl_dev` | `tasks/jl/canvas-grade-automation` |
| chat-bot | lv | `lv` | `tasks/lv/chat-bot` |
| cms-builder | gyy | `gyy` | `tasks/gyy/cms-builder` |
| contact-manager | junteng_dev | `junteng_dev` | `tasks/junteng/contact-manager` |
| content-manager | yuxuan-dev | `yuxuan-dev` | `tasks/yuxuan/content-manager` |
| content-scheduler | gyy | `gyy` | `tasks/gyy/content-scheduler` |
| coupon-manager | fan-dev | `fan-dev` | `tasks/fan/coupon-manager` |
| crm-system | lueyang-dev | `lueyang-dev` | `tasks/lueyang/crm-system` |
| data-analytics | ruige | `ruige` | `tasks/ruige/data-analytics` |
| data-validator | yuzhen-dev | `yuzhen-dev` | `tasks/yuzhen/data-validator` |
| deal-manager | lueyang-dev | `lueyang-dev` | `tasks/lueyang/deal-manager` |
| deployment-tool | xiaochen_dev | `xiaochen_dev` | `tasks/xiaochen/deployment-tool` |
| email-campaign | lueyang-dev | `lueyang-dev` | `tasks/lueyang/email-campaign` |
| email-classification-system | jl_dev | `jl_dev` | `tasks/jl/email-classification-system` |
| error-tracker | xiaochen_dev | `xiaochen_dev` | `tasks/xiaochen/error-tracker` |
| expense-tracker | ruige | `ruige` | `tasks/ruige/expense-tracker` |
| feedback-collector | lv | `lv` | `tasks/lv/feedback-collector` |
| file-manager | ruige | `ruige` | `tasks/ruige/file-manager` |
| follow-up-reminder | lueyang-dev | `lueyang-dev` | `tasks/lueyang/follow-up-reminder` |
| form-builder | yuzhen-dev | `yuzhen-dev` | `tasks/yuzhen/form-builder` |
| image-processor | wenshuo-dev | `wenshuo-dev` | `tasks/wenshuo/image-processor` |
| invoice-generator | yuzhen-dev | `yuzhen-dev` | `tasks/yuzhen/invoice-generator` |
| load-balancer | zhaochen | `zhaochen` | `tasks/zhaochen/load-balancer` |
| monitoring-agent | xiaochen_dev | `xiaochen_dev` | `tasks/xiaochen/monitoring-agent` |
| network-analyzer | yuxuan-dev | `yuxuan-dev` | `tasks/yuxuan/network-analyzer` |
| order-processor | junteng_dev | `junteng_dev` | `tasks/junteng/order-processor` |
| payment-processor | yuzhen-dev | `yuzhen-dev` | `tasks/yuzhen/payment-processor` |
| pdf-report-generator | jl_dev | `jl_dev` | `tasks/jl/pdf-report-generator` |
| permission-manager | yuzhen-dev | `yuzhen-dev` | `tasks/yuzhen/permission-manager` |
| personalization-service | lv | `lv` | `tasks/lv/personalization-service` |
| price-tracker | fan-dev | `fan-dev` | `tasks/fan/price-tracker` |
| product-catalog | junteng_dev | `junteng_dev` | `tasks/junteng/product-catalog` |
| qr-generator | junxian_dev | `junxian_dev` | `tasks/junxian/qr-generator` |
| reminder-service | junteng_dev | `junteng_dev` | `tasks/junteng/reminder-service` |
| sales-pipeline | lueyang-dev | `lueyang-dev` | `tasks/lueyang/sales-pipeline` |
| search-engine | wenshuo-dev | `wenshuo-dev` | `tasks/wenshuo/search-engine` |
| security-scanner | xiaochen_dev | `xiaochen_dev` | `tasks/xiaochen/security-scanner` |
| sentiment-analyzer | lv | `lv` | `tasks/lv/sentiment-analyzer` |
| shipment-tracker | junteng_dev | `junteng_dev` | `tasks/junteng/shipment-tracker` |
| social-publisher | gyy | `gyy` | `tasks/gyy/social-publisher` |
| subtitle-generator | haoze | `haoze` | `tasks/haoze/subtitle-generator` |
| task-scheduler | yuxuan-dev | `yuxuan-dev` | `tasks/yuxuan/task-scheduler` |
| template-engine | zhaochen | `zhaochen` | `tasks/zhaochen/template-engine` |
| translation-api | junxian_dev | `junxian_dev` | `tasks/junxian/translation-api` |
| video-trimmer | haoze | `haoze` | `tasks/haoze/video-trimmer` |
| voice-processor | lv | `lv` | `tasks/lv/voice-processor` |

## Audit notes

- Requirements come from `tasks/examples/example-task/readme.txt` and the example task layout.
- Required content checks: non-empty, English-only `docs/task.md` and `docs/agent_system_prompt.md`; a `task_config.json` with a non-empty `needed_mcp_servers` and a non-empty `needed_local_tools` containing `claim_done`.
- `docs/user_system_prompt.md` is optional, but must be English-only when non-empty. `evaluation/main.py`, `preprocess/main.py`, `initial_workspace/` and `groundtruth_workspace/` are optional; only their existence is checked.
- The 29 tasks introduced by the latest task commits on the developer branches were all still missing `task_config.json`, so they were recorded as `implementing` in Notion and are not part of this pool.
- This pool mirrors the `implemented` entries already present in the tracker; it does not re-classify them.
