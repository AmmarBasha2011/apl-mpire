Last updated: 2026-12-04

# مكتبة mpire للغة APL

مكتبة mpire للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mpire`.

## التثبيت

```
عمار مكتبة تحميل mpire
```

أو من داخل مشروعك:

```apl
استورد mpire
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mpire`، فلازم تكون متسطبة:

```
pip install mpire
```

## الكلمات اللي بتضيفها

**240 عنصراً عربياً** (الدوال: 197، الثوابت: 43).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مبير_استثناء_إيقاف_وركير` | `mpire.exception.StopWorker` | دالة |
| `مبير_استثناء_احذف_هيغليغتينج` | `mpire.exception.remove_highlighting` | دالة |
| `مبير_استثناء_بوبولات_استثناء` | `mpire.exception.populate_exception` | دالة |
| `مبير_استثناء_كانوت_بيكل_استثناء_خطأ` | `mpire.exception.CannotPickleExceptionError` | دالة |
| `مبير_استثناء_هيغليغت_تراسيباك` | `mpire.exception.highlight_traceback` | دالة |
| `مبير_استثناء_ينتيروبت_وركير` | `mpire.exception.InterruptWorker` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة` | `mpire.async_result.AsyncResult` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة_انتظار` | `mpire.async_result.AsyncResult.wait` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة_جلب` | `mpire.async_result.AsyncResult.get` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة_ريدي` | `mpire.async_result.AsyncResult.ready` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة_سوكسيسفول` | `mpire.async_result.AsyncResult.successful` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة_ويث_استثناء_جيتير` | `mpire.async_result.AsyncResultWithExceptionGetter` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة_ويث_استثناء_جيتير_جلب_استثناء` | `mpire.async_result.AsyncResultWithExceptionGetter.get_exception` | دالة |
| `مبير_اسينك_نتيجة_اسينك_نتيجة_ويث_استثناء_جيتير_ريسيت` | `mpire.async_result.AsyncResultWithExceptionGetter.reset` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_نتيجة_مكرر` | `mpire.async_result.UnorderedAsyncResultIterator` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_نتيجة_مكرر_احذف_فروم_ذاكرة_مؤقتة` | `mpire.async_result.UnorderedAsyncResultIterator.remove_from_cache` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_نتيجة_مكرر_التالي` | `mpire.async_result.UnorderedAsyncResultIterator.next` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_نتيجة_مكرر_انتظار` | `mpire.async_result.UnorderedAsyncResultIterator.wait` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_نتيجة_مكرر_جلب_استثناء` | `mpire.async_result.UnorderedAsyncResultIterator.get_exception` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_نتيجة_مكرر_ضبط_طول` | `mpire.async_result.UnorderedAsyncResultIterator.set_length` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_يكسيت_نتيجة_مكرر` | `mpire.async_result.UnorderedAsyncExitResultIterator` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_يكسيت_نتيجة_مكرر_جلب_ريسولتس` | `mpire.async_result.UnorderedAsyncExitResultIterator.get_results` | دالة |
| `مبير_اسينك_نتيجة_ونورديريد_اسينك_يكسيت_نتيجة_مكرر_ريسيت` | `mpire.async_result.UnorderedAsyncExitResultIterator.reset` | دالة |
| `مبير_بارامس_تشيك_بروجريس_بار_خيارات` | `mpire.params.check_progress_bar_options` | دالة |
| `مبير_بارامس_تشيك_رقم` | `mpire.params.check_number` | دالة |
| `مبير_بارامس_تشيك_طبّق_باراميتيرس` | `mpire.params.check_map_parameters` | دالة |
| `مبير_بارامس_جلب_رقم_من_تاسكس` | `mpire.params.get_number_of_tasks` | دالة |
| `مبير_بارامس_وركير_بول_بارامس` | `mpire.params.WorkerPoolParams` | دالة |
| `مبير_بارامس_وركير_طبّق_بارامس` | `mpire.params.WorkerMapParams` | دالة |
| `مبير_بروجريس_بار_بروجريس_بار_هاندلير` | `mpire.progress_bar.ProgressBarHandler` | دالة |
| `مبير_بروجريس_بار_بروجريس_بار_هاندلير_ضبط_استثناء` | `mpire.progress_bar.ProgressBarHandler.set_exception` | دالة |
| `مبير_بروجريس_بار_بروجريس_بار_هاندلير_ضبط_جديد_إجمالي` | `mpire.progress_bar.ProgressBarHandler.set_new_total` | دالة |
| `مبير_بول_وركير_بول` | `mpire.pool.WorkerPool` | دالة |
| `مبير_بول_وركير_بول_إيقاف_اند_اربط` | `mpire.pool.WorkerPool.stop_and_join` | دالة |
| `مبير_بول_وركير_بول_ابلي` | `mpire.pool.WorkerPool.apply` | دالة |
| `مبير_بول_وركير_بول_ابلي_اسينك` | `mpire.pool.WorkerPool.apply_async` | دالة |
| `مبير_بول_وركير_بول_اربط` | `mpire.pool.WorkerPool.join` | دالة |
| `مبير_بول_وركير_بول_باس_عند_وركير_يد` | `mpire.pool.WorkerPool.pass_on_worker_id` | دالة |
| `مبير_بول_وركير_بول_برينت_ينسيغتس` | `mpire.pool.WorkerPool.print_insights` | دالة |
| `مبير_بول_وركير_بول_تيرمينات` | `mpire.pool.WorkerPool.terminate` | دالة |
| `مبير_بول_وركير_بول_جلب_يكسيت_ريسولتس` | `mpire.pool.WorkerPool.get_exit_results` | دالة |
| `مبير_بول_وركير_بول_جلب_ينسيغتس` | `mpire.pool.WorkerPool.get_insights` | دالة |
| `مبير_بول_وركير_بول_ضبط_شاريد_وبجيكتس` | `mpire.pool.WorkerPool.set_shared_objects` | دالة |
| `مبير_بول_وركير_بول_ضبط_كيب_اليف` | `mpire.pool.WorkerPool.set_keep_alive` | دالة |
| `مبير_بول_وركير_بول_ضبط_وردير_تاسكس` | `mpire.pool.WorkerPool.set_order_tasks` | دالة |
| `مبير_بول_وركير_بول_ضبط_وس_وركير_حالة` | `mpire.pool.WorkerPool.set_use_worker_state` | دالة |
| `مبير_بول_وركير_بول_طبّق` | `mpire.pool.WorkerPool.map` | دالة |
| `مبير_بول_وركير_بول_طبّق_ونورديريد` | `mpire.pool.WorkerPool.map_unordered` | دالة |
| `مبير_بول_وركير_بول_يماب` | `mpire.pool.WorkerPool.imap` | دالة |
| `مبير_بول_وركير_بول_يماب_ونورديريد` | `mpire.pool.WorkerPool.imap_unordered` | دالة |
| `مبير_تقدم_وتيلس_تقدم_بوسيتيون_ريجيستير` | `mpire.tqdm_utils.TqdmPositionRegister` | دالة |
| `مبير_تقدم_وتيلس_تقدم_بوسيتيون_ريجيستير_جلب_هيغيست_بروجريس_بار_بوسيتيون` | `mpire.tqdm_utils.TqdmPositionRegister.get_highest_progress_bar_position` | دالة |
| `مبير_تقدم_وتيلس_تقدم_بوسيتيون_ريجيستير_ريجيستير_بروجريس_بار_بوسيتيون` | `mpire.tqdm_utils.TqdmPositionRegister.register_progress_bar_position` | دالة |
| `مبير_تقدم_وتيلس_تقدم_بوسيتيون_ريجيستير_ريسيت_بروجريس_بار_بوسيتيونس` | `mpire.tqdm_utils.TqdmPositionRegister.reset_progress_bar_positions` | دالة |
| `مبير_تقدم_وتيلس_تقدم_ماناجير` | `mpire.tqdm_utils.TqdmManager` | دالة |
| `مبير_تقدم_وتيلس_تقدم_ماناجير_إيقاف_ماناجير` | `mpire.tqdm_utils.TqdmManager.stop_manager` | دالة |
| `مبير_تقدم_وتيلس_تقدم_ماناجير_بدء_ماناجير` | `mpire.tqdm_utils.TqdmManager.start_manager` | دالة |
| `مبير_تقدم_وتيلس_تقدم_ماناجير_جلب_كونيكتيون_ديتيلس` | `mpire.tqdm_utils.TqdmManager.get_connection_details` | دالة |
| `مبير_تقدم_وتيلس_تقدم_ماناجير_ضبط_كونيكتيون_ديتيلس` | `mpire.tqdm_utils.TqdmManager.set_connection_details` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير` | `mpire.tqdm_utils.TqdmMpire` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_تشيك_خيارات` | `mpire.tqdm_utils.TqdmMpire.check_options` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_حدّث` | `mpire.tqdm_utils.TqdmMpire.update` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_حدّث_إجمالي` | `mpire.tqdm_utils.TqdmMpire.update_total` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_داشبورد_فقط` | `mpire.tqdm_utils.TqdmMpireDashboardOnly` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_داشبورد_فقط_ديسبلي` | `mpire.tqdm_utils.TqdmMpireDashboardOnly.display` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_ريتش` | `mpire.tqdm_utils.TqdmMpireRich` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_ريتش_تشيك_خيارات` | `mpire.tqdm_utils.TqdmMpireRich.check_options` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_ريتش_ديسبلي` | `mpire.tqdm_utils.TqdmMpireRich.display` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_ستد` | `mpire.tqdm_utils.TqdmMpireStd` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_ستد_فينال_ريفريش` | `mpire.tqdm_utils.TqdmMpireStd.final_refresh` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_ضبط_مين_بروجريس_بار` | `mpire.tqdm_utils.TqdmMpire.set_main_progress_bar` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_فينال_ريفريش` | `mpire.tqdm_utils.TqdmMpire.final_refresh` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_نوتيبوك` | `mpire.tqdm_utils.TqdmMpireNotebook` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_نوتيبوك_تشيك_خيارات` | `mpire.tqdm_utils.TqdmMpireNotebook.check_options` | دالة |
| `مبير_تقدم_وتيلس_تقدم_مبير_نوتيبوك_حدّث_إجمالي` | `mpire.tqdm_utils.TqdmMpireNotebook.update_total` | دالة |
| `مبير_تقدم_وتيلس_جلب_تقدم` | `mpire.tqdm_utils.get_tqdm` | دالة |
| `مبير_داشبورد_داشبورد_بدء_داشبورد` | `mpire.dashboard.dashboard.start_dashboard` | دالة |
| `مبير_داشبورد_داشبورد_بروجريس_بار_جديد` | `mpire.dashboard.dashboard.progress_bar_new` | دالة |
| `مبير_داشبورد_داشبورد_بروجريس_بار_حدّث` | `mpire.dashboard.dashboard.progress_bar_update` | دالة |
| `مبير_داشبورد_داشبورد_شوتدون_داشبورد` | `mpire.dashboard.dashboard.shutdown_dashboard` | دالة |
| `مبير_داشبورد_داشبورد_فهرس` | `mpire.dashboard.dashboard.index` | دالة |
| `مبير_داشبورد_داشبورد_كونيكت_إلى_داشبورد` | `mpire.dashboard.dashboard.connect_to_dashboard` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ستارتيد_يفينت` | `mpire.dashboard.connection_classes.DashboardStartedEvent` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ستارتيد_يفينت_انتظار` | `mpire.dashboard.connection_classes.DashboardStartedEvent.wait` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ستارتيد_يفينت_ريسيت` | `mpire.dashboard.connection_classes.DashboardStartedEvent.reset` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ستارتيد_يفينت_ضبط` | `mpire.dashboard.connection_classes.DashboardStartedEvent.set` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ستارتيد_يفينت_هل_ضبط` | `mpire.dashboard.connection_classes.DashboardStartedEvent.is_set` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ستارتيد_يفينت_ينيت` | `mpire.dashboard.connection_classes.DashboardStartedEvent.init` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ماناجير` | `mpire.dashboard.connection_classes.DashboardManager` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ماناجير_كونيكتيون_ديتيلس` | `mpire.dashboard.connection_classes.DashboardManagerConnectionDetails` | دالة |
| `مبير_داشبورد_كونيكتيون_كلاسيس_داشبورد_ماناجير_كونيكتيون_ديتيلس_امسح` | `mpire.dashboard.connection_classes.DashboardManagerConnectionDetails.clear` | دالة |
| `مبير_داشبورد_كونيكتيون_وتيلس_جلب_داشبورد_كونيكتيون_ديتيلس` | `mpire.dashboard.connection_utils.get_dashboard_connection_details` | دالة |
| `مبير_داشبورد_كونيكتيون_وتيلس_ضبط_داشبورد_كونيكتيون` | `mpire.dashboard.connection_utils.set_dashboard_connection` | دالة |
| `مبير_داشبورد_ماناجير_بدء_ماناجير_سيرفير` | `mpire.dashboard.manager.start_manager_server` | دالة |
| `مبير_داشبورد_ماناجير_جلب_داشبورد_تقدم_ديتيلس_قاموس` | `mpire.dashboard.manager.get_dashboard_tqdm_details_dict` | دالة |
| `مبير_داشبورد_ماناجير_جلب_داشبورد_تقدم_قاموس` | `mpire.dashboard.manager.get_dashboard_tqdm_dict` | دالة |
| `مبير_داشبورد_ماناجير_جلب_داشبورد_تقدم_قفل` | `mpire.dashboard.manager.get_dashboard_tqdm_lock` | دالة |
| `مبير_داشبورد_ماناجير_جلب_ماناجير_كلينت_ديكتس` | `mpire.dashboard.manager.get_manager_client_dicts` | دالة |
| `مبير_داشبورد_ماناجير_شوتدون_ماناجير_سيرفير` | `mpire.dashboard.manager.shutdown_manager_server` | دالة |
| `مبير_داشبورد_وتيلس_جد_كالينج_أسطر` | `mpire.dashboard.utils.find_calling_lines` | دالة |
| `مبير_داشبورد_وتيلس_جلب_تو_افيلابل_بورتس` | `mpire.dashboard.utils.get_two_available_ports` | دالة |
| `مبير_داشبورد_وتيلس_جلب_ستاكليفيل` | `mpire.dashboard.utils.get_stacklevel` | دالة |
| `مبير_داشبورد_وتيلس_جلب_فونكتيون_ديتيلس` | `mpire.dashboard.utils.get_function_details` | دالة |
| `مبير_داشبورد_وتيلس_ضبط_ستاكليفيل` | `mpire.dashboard.utils.set_stacklevel` | دالة |
| `مبير_سيجنال_ديسابل_كيبورد_ينتيروبت_سيجنال` | `mpire.signal.DisableKeyboardInterruptSignal` | دالة |
| `مبير_سيجنال_ديليد_كيبورد_ينتيروبت` | `mpire.signal.DelayedKeyboardInterrupt` | دالة |
| `مبير_سيجنال_ديليد_كيبورد_ينتيروبت_هاندلير` | `mpire.signal.DelayedKeyboardInterrupt.handler` | دالة |
| `مبير_سيجنال_يجنور_كيبورد_ينتيروبت` | `mpire.signal.ignore_keyboard_interrupt` | دالة |
| `مبير_كومس_وركير_كومس` | `mpire.comms.WorkerComms` | دالة |
| `مبير_كومس_وركير_كومس_أدرج_بويسون_بيل` | `mpire.comms.WorkerComms.insert_poison_pill` | دالة |
| `مبير_كومس_وركير_كومس_أدرج_بويسون_بيل_ريسولتس_ليستينير` | `mpire.comms.WorkerComms.insert_poison_pill_results_listener` | دالة |
| `مبير_كومس_وركير_كومس_أدرج_نون_ليثال_بويسون_بيل` | `mpire.comms.WorkerComms.insert_non_lethal_poison_pill` | دالة |
| `مبير_كومس_وركير_كومس_أضف_ابلي_تاسك` | `mpire.comms.WorkerComms.add_apply_task` | دالة |
| `مبير_كومس_وركير_كومس_أضف_تاسك` | `mpire.comms.WorkerComms.add_task` | دالة |
| `مبير_كومس_وركير_كومس_أضف_جديد_طبّق_بارامس` | `mpire.comms.WorkerComms.add_new_map_params` | دالة |
| `مبير_كومس_وركير_كومس_أضف_ريسولتس` | `mpire.comms.WorkerComms.add_results` | دالة |
| `مبير_كومس_وركير_كومس_اربط_تاسك_كويويس` | `mpire.comms.WorkerComms.join_task_queues` | دالة |
| `مبير_كومس_وركير_كومس_اربط_ريسولتس_كويويس` | `mpire.comms.WorkerComms.join_results_queues` | دالة |
| `مبير_كومس_وركير_كومس_استثناء_ثرون` | `mpire.comms.WorkerComms.exception_thrown` | دالة |
| `مبير_كومس_وركير_كومس_امسح_بروجريس_بار_شوتدون` | `mpire.comms.WorkerComms.clear_progress_bar_shutdown` | دالة |
| `مبير_كومس_وركير_كومس_امسح_بروجريس_بار_كومبليت` | `mpire.comms.WorkerComms.clear_progress_bar_complete` | دالة |
| `مبير_كومس_وركير_كومس_امسح_كيب_وردير` | `mpire.comms.WorkerComms.clear_keep_order` | دالة |
| `مبير_كومس_وركير_كومس_انتظار_فور_استثناء_ثرون` | `mpire.comms.WorkerComms.wait_for_exception_thrown` | دالة |
| `مبير_كومس_وركير_كومس_انتظار_فور_كل_ريسولتس_ريسيفيد` | `mpire.comms.WorkerComms.wait_for_all_results_received` | دالة |
| `مبير_كومس_وركير_كومس_انتظار_ونتيل_بروجريس_بار_هل_كومبليت` | `mpire.comms.WorkerComms.wait_until_progress_bar_is_complete` | دالة |
| `مبير_كومس_وركير_كومس_تاسك_دون` | `mpire.comms.WorkerComms.task_done` | دالة |
| `مبير_كومس_وركير_كومس_تاسك_كومبليتيد_بروجريس_بار` | `mpire.comms.WorkerComms.task_completed_progress_bar` | دالة |
| `مبير_كومس_وركير_كومس_جلب_استثناء_ثرون_جوب_يد` | `mpire.comms.WorkerComms.get_exception_thrown_job_id` | دالة |
| `مبير_كومس_وركير_كومس_جلب_تاسك` | `mpire.comms.WorkerComms.get_task` | دالة |
| `مبير_كومس_وركير_كومس_جلب_تاسكس_كومبليتيد_بروجريس_بار` | `mpire.comms.WorkerComms.get_tasks_completed_progress_bar` | دالة |
| `مبير_كومس_وركير_كومس_جلب_ريسولتس` | `mpire.comms.WorkerComms.get_results` | دالة |
| `مبير_كومس_وركير_كومس_جلب_وركير_رونينج_تاسك` | `mpire.comms.WorkerComms.get_worker_running_task` | دالة |
| `مبير_كومس_وركير_كومس_جلب_وركير_رونينج_تاسك_قفل` | `mpire.comms.WorkerComms.get_worker_running_task_lock` | دالة |
| `مبير_كومس_وركير_كومس_جلب_وركير_ريستارتس` | `mpire.comms.WorkerComms.get_worker_restarts` | دالة |
| `مبير_كومس_وركير_كومس_جلب_وركير_وركينج_عند_جوب` | `mpire.comms.WorkerComms.get_worker_working_on_job` | دالة |
| `مبير_كومس_وركير_كومس_درين_اند_اربط_كويوي` | `mpire.comms.WorkerComms.drain_and_join_queue` | دالة |
| `مبير_كومس_وركير_كومس_درين_ريسولتس_كويوي_تيرمينات_وركير` | `mpire.comms.WorkerComms.drain_results_queue_terminate_worker` | دالة |
| `مبير_كومس_وركير_كومس_درين_كويويس` | `mpire.comms.WorkerComms.drain_queues` | دالة |
| `مبير_كومس_وركير_كومس_ريسيت` | `mpire.comms.WorkerComms.reset` | دالة |
| `مبير_كومس_وركير_كومس_ريسيت_بروجريس` | `mpire.comms.WorkerComms.reset_progress` | دالة |
| `مبير_كومس_وركير_كومس_ريسيت_ريسولتس_ريسيفيد` | `mpire.comms.WorkerComms.reset_results_received` | دالة |
| `مبير_كومس_وركير_كومس_ريسيت_وركير_ريستارت` | `mpire.comms.WorkerComms.reset_worker_restart` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_استثناء_ثرون` | `mpire.comms.WorkerComms.signal_exception_thrown` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_بروجريس_بار_شوتدون` | `mpire.comms.WorkerComms.signal_progress_bar_shutdown` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_بروجريس_بار_كومبليت` | `mpire.comms.WorkerComms.signal_progress_bar_complete` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_كيب_وردير` | `mpire.comms.WorkerComms.signal_keep_order` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_كيل_سيجنال_ريسيفيد` | `mpire.comms.WorkerComms.signal_kill_signal_received` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_اليف` | `mpire.comms.WorkerComms.signal_worker_alive` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_تاسك_ستارتيد` | `mpire.comms.WorkerComms.signal_worker_task_started` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_تاسك_كومبليتيد` | `mpire.comms.WorkerComms.signal_worker_task_completed` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_ديد` | `mpire.comms.WorkerComms.signal_worker_dead` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_ريستارت` | `mpire.comms.WorkerComms.signal_worker_restart` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_ريستارت_شرط` | `mpire.comms.WorkerComms.signal_worker_restart_condition` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_وركينج_عند_جوب` | `mpire.comms.WorkerComms.signal_worker_working_on_job` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_يكسيت_ستارتيد` | `mpire.comms.WorkerComms.signal_worker_exit_started` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_يكسيت_كومبليتيد` | `mpire.comms.WorkerComms.signal_worker_exit_completed` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_ينيت_ستارتيد` | `mpire.comms.WorkerComms.signal_worker_init_started` | دالة |
| `مبير_كومس_وركير_كومس_سيجنال_وركير_ينيت_كومبليتيد` | `mpire.comms.WorkerComms.signal_worker_init_completed` | دالة |
| `مبير_كومس_وركير_كومس_ضبط_وركير_رونينج_تاسك` | `mpire.comms.WorkerComms.set_worker_running_task` | دالة |
| `مبير_كومس_وركير_كومس_كيب_وردير` | `mpire.comms.WorkerComms.keep_order` | دالة |
| `مبير_كومس_وركير_كومس_كيل_سيجنال_ريسيفيد` | `mpire.comms.WorkerComms.kill_signal_received` | دالة |
| `مبير_كومس_وركير_كومس_هل_وركير_اليف` | `mpire.comms.WorkerComms.is_worker_alive` | دالة |
| `مبير_كومس_وركير_كومس_هل_ينيتياليزيد` | `mpire.comms.WorkerComms.is_initialized` | دالة |
| `مبير_كومس_وركير_كومس_يملك_وركير_تاسك_تيميد_اوت` | `mpire.comms.WorkerComms.has_worker_task_timed_out` | دالة |
| `مبير_كومس_وركير_كومس_يملك_وركير_يكسيت_تيميد_اوت` | `mpire.comms.WorkerComms.has_worker_exit_timed_out` | دالة |
| `مبير_كومس_وركير_كومس_يملك_وركير_ينيت_تيميد_اوت` | `mpire.comms.WorkerComms.has_worker_init_timed_out` | دالة |
| `مبير_كومس_وركير_كومس_ينيت_كومس` | `mpire.comms.WorkerComms.init_comms` | دالة |
| `مبير_كونتيكست_ثريدينج_كونتيكست` | `mpire.context.ThreadingContext` | دالة |
| `مبير_كونتيكست_ثريدينج_كونتيكست_R_قفل` | `mpire.context.ThreadingContext.RLock` | دالة |
| `مبير_كونتيكست_ثريدينج_كونتيكست_قفل` | `mpire.context.ThreadingContext.Lock` | دالة |
| `مبير_وتيلس_إنشاء_تزامن_ماناجير` | `mpire.utils.create_sync_manager` | دالة |
| `مبير_وتيلس_ابلي_نومبي_تشونكينج` | `mpire.utils.apply_numpy_chunking` | دالة |
| `مبير_وتيلس_جلب_ن_تشونكس` | `mpire.utils.get_n_chunks` | دالة |
| `مبير_وتيلس_ضبط_كبو_افينيتي` | `mpire.utils.set_cpu_affinity` | دالة |
| `مبير_وتيلس_فورمات_ثوانٍ` | `mpire.utils.format_seconds` | دالة |
| `مبير_وتيلس_ماك_سينجل_ارجومينتس` | `mpire.utils.make_single_arguments` | دالة |
| `مبير_وتيلس_مقطع_تاسكس` | `mpire.utils.chunk_tasks` | دالة |
| `مبير_وتيلس_نون_بيكليد_تزامن_ماناجير` | `mpire.utils.NonPickledSyncManager` | دالة |
| `مبير_وتيلس_وقت_يت` | `mpire.utils.TimeIt` | دالة |
| `مبير_وركير_ثريدينج_وركير` | `mpire.worker.ThreadingWorker` | دالة |
| `مبير_وركير_ديل_سباون_وركير` | `mpire.worker.DillSpawnWorker` | دالة |
| `مبير_وركير_ديل_فورك_سيرفير_وركير` | `mpire.worker.DillForkServerWorker` | دالة |
| `مبير_وركير_ديل_فورك_وركير` | `mpire.worker.DillForkWorker` | دالة |
| `مبير_وركير_سباون_وركير` | `mpire.worker.SpawnWorker` | دالة |
| `مبير_وركير_فورك_سيرفير_وركير` | `mpire.worker.ForkServerWorker` | دالة |
| `مبير_وركير_فورك_وركير` | `mpire.worker.ForkWorker` | دالة |
| `مبير_وركير_مجرد_وركير` | `mpire.worker.AbstractWorker` | دالة |
| `مبير_وركير_مجرد_وركير_شغّل` | `mpire.worker.AbstractWorker.run` | دالة |
| `مبير_وركير_وركير_فاكتوري` | `mpire.worker.worker_factory` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس` | `mpire.insights.WorkerInsights` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس_جلب_أقصى_تاسك_دوراتيون_قائمة` | `mpire.insights.WorkerInsights.get_max_task_duration_list` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس_جلب_ينسيغتس` | `mpire.insights.WorkerInsights.get_insights` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس_جلب_ينسيغتس_نص` | `mpire.insights.WorkerInsights.get_insights_string` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس_حدّث_بدء_وب_وقت` | `mpire.insights.WorkerInsights.update_start_up_time` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس_حدّث_تاسك_ينسيغتس` | `mpire.insights.WorkerInsights.update_task_insights` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس_حدّث_ن_كومبليتيد_تاسكس` | `mpire.insights.WorkerInsights.update_n_completed_tasks` | دالة |
| `مبير_ينسيغتس_وركير_ينسيغتس_ريسيت_ينسيغتس` | `mpire.insights.WorkerInsights.reset_insights` | دالة |
| `مبير_اسينك_نتيجة_EXIT_FUNC` | `mpire.async_result.EXIT_FUNC` | ثابت |
| `مبير_اسينك_نتيجة_INIT_FUNC` | `mpire.async_result.INIT_FUNC` | ثابت |
| `مبير_بارامس_افتراضي_START_ميثود` | `mpire.params.DEFAULT_START_METHOD` | ثابت |
| `مبير_بارامس_رونينج_MACOS` | `mpire.params.RUNNING_MACOS` | ثابت |
| `مبير_بروجريس_بار_بويسون_PILL` | `mpire.progress_bar.POISON_PILL` | ثابت |
| `مبير_بروجريس_بار_تاريخ_ووقت_فورمات` | `mpire.progress_bar.DATETIME_FORMAT` | ثابت |
| `مبير_بول_EXIT_FUNC` | `mpire.pool.EXIT_FUNC` | ثابت |
| `مبير_بول_INIT_FUNC` | `mpire.pool.INIT_FUNC` | ثابت |
| `مبير_بول_MAIN_بروسيس` | `mpire.pool.MAIN_PROCESS` | ثابت |
| `مبير_بول_NUMPY_ينستاليد` | `mpire.pool.NUMPY_INSTALLED` | ثابت |
| `مبير_بول_افتراضي_START_ميثود` | `mpire.pool.DEFAULT_START_METHOD` | ثابت |
| `مبير_بول_بويسون_PILL` | `mpire.pool.POISON_PILL` | ثابت |
| `مبير_بول_رونينج_نوافذ` | `mpire.pool.RUNNING_WINDOWS` | ثابت |
| `مبير_تقدم_وتيلس_RICH_افيلابل` | `mpire.tqdm_utils.RICH_AVAILABLE` | ثابت |
| `مبير_تقدم_وتيلس_بروجريس_BAR_افتراضي_STYLE` | `mpire.tqdm_utils.PROGRESS_BAR_DEFAULT_STYLE` | ثابت |
| `مبير_داشبورد_وتيلس_داشبورد_فونكتيون_ستاكليفيل` | `mpire.dashboard.utils.DASHBOARD_FUNCTION_STACKLEVEL` | ثابت |
| `مبير_سيجنال_SIG_IGN` | `mpire.signal.SIG_IGN` | ثابت |
| `مبير_سيجنال_سيجينت` | `mpire.signal.SIGINT` | ثابت |
| `مبير_كومس_APPLY_PILL` | `mpire.comms.APPLY_PILL` | ثابت |
| `مبير_كومس_EXIT_FUNC` | `mpire.comms.EXIT_FUNC` | ثابت |
| `مبير_كومس_INIT_FUNC` | `mpire.comms.INIT_FUNC` | ثابت |
| `مبير_كومس_MAIN_بروسيس` | `mpire.comms.MAIN_PROCESS` | ثابت |
| `مبير_كومس_NEW_MAP_بارامس_PILL` | `mpire.comms.NEW_MAP_PARAMS_PILL` | ثابت |
| `مبير_كومس_NON_ليثال_بويسون_PILL` | `mpire.comms.NON_LETHAL_POISON_PILL` | ثابت |
| `مبير_كومس_بويسون_PILL` | `mpire.comms.POISON_PILL` | ثابت |
| `مبير_كومس_رونينج_نوافذ` | `mpire.comms.RUNNING_WINDOWS` | ثابت |
| `مبير_كونتيكست_FORK_افيلابل` | `mpire.context.FORK_AVAILABLE` | ثابت |
| `مبير_كونتيكست_افتراضي_START_ميثود` | `mpire.context.DEFAULT_START_METHOD` | ثابت |
| `مبير_كونتيكست_رونينج_MACOS` | `mpire.context.RUNNING_MACOS` | ثابت |
| `مبير_كونتيكست_رونينج_نوافذ` | `mpire.context.RUNNING_WINDOWS` | ثابت |
| `مبير_وتيلس_NUMPY_ينستاليد` | `mpire.utils.NUMPY_INSTALLED` | ثابت |
| `مبير_وتيلس_رونينج_MACOS` | `mpire.utils.RUNNING_MACOS` | ثابت |
| `مبير_وتيلس_رونينج_نوافذ` | `mpire.utils.RUNNING_WINDOWS` | ثابت |
| `مبير_وركير_APPLY_PILL` | `mpire.worker.APPLY_PILL` | ثابت |
| `مبير_وركير_DILL_ينستاليد` | `mpire.worker.DILL_INSTALLED` | ثابت |
| `مبير_وركير_EXIT_FUNC` | `mpire.worker.EXIT_FUNC` | ثابت |
| `مبير_وركير_FORK_افيلابل` | `mpire.worker.FORK_AVAILABLE` | ثابت |
| `مبير_وركير_INIT_FUNC` | `mpire.worker.INIT_FUNC` | ثابت |
| `مبير_وركير_NEW_MAP_بارامس_PILL` | `mpire.worker.NEW_MAP_PARAMS_PILL` | ثابت |
| `مبير_وركير_NON_ليثال_بويسون_PILL` | `mpire.worker.NON_LETHAL_POISON_PILL` | ثابت |
| `مبير_وركير_NUMPY_ينستاليد` | `mpire.worker.NUMPY_INSTALLED` | ثابت |
| `مبير_وركير_بويسون_PILL` | `mpire.worker.POISON_PILL` | ثابت |
| `مبير_وركير_رونينج_نوافذ` | `mpire.worker.RUNNING_WINDOWS` | ثابت |
