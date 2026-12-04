# مكتبة garminconnect للغة APL

مكتبة garminconnect للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `garminconnect`.

## التثبيت

```
عمار مكتبة تحميل garminconnect
```

أو من داخل مشروعك:

```apl
استورد garminconnect
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `garminconnect`، فلازم تكون متسطبة:

```
pip install garminconnect
```

## الكلمات اللي بتضيفها

**254 عنصراً عربياً** (الدوال: 196، الثوابت: 58).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جارمينكونيكت_جارمين` | `garminconnect.Garmin` | دالة |
| `جارمينكونيكت_جارمين_أضف_بودي_كومبوسيتيون` | `garminconnect.Garmin.add_body_composition` | دالة |
| `جارمينكونيكت_جارمين_أضف_جير_إلى_اكتيفيتي` | `garminconnect.Garmin.add_gear_to_activity` | دالة |
| `جارمينكونيكت_جارمين_أضف_هيدراتيون_بيانات` | `garminconnect.Garmin.add_hydration_data` | دالة |
| `جارمينكونيكت_جارمين_أضف_ويغ_ين` | `garminconnect.Garmin.add_weigh_in` | دالة |
| `جارمينكونيكت_جارمين_أضف_ويغ_ين_ويث_تيميستامبس` | `garminconnect.Garmin.add_weigh_in_with_timestamps` | دالة |
| `جارمينكونيكت_جارمين_إنشاء_مانوال_اكتيفيتي` | `garminconnect.Garmin.create_manual_activity` | دالة |
| `جارمينكونيكت_جارمين_إنشاء_مانوال_اكتيفيتي_فروم_جسون` | `garminconnect.Garmin.create_manual_activity_from_json` | دالة |
| `جارمينكونيكت_جارمين_احذف_اكتيفيتي` | `garminconnect.Garmin.delete_activity` | دالة |
| `جارمينكونيكت_جارمين_احذف_بلود_بريسور` | `garminconnect.Garmin.delete_blood_pressure` | دالة |
| `جارمينكونيكت_جارمين_احذف_جير_فروم_اكتيفيتي` | `garminconnect.Garmin.remove_gear_from_activity` | دالة |
| `جارمينكونيكت_جارمين_احذف_وركاوت` | `garminconnect.Garmin.delete_workout` | دالة |
| `جارمينكونيكت_جارمين_احذف_ويغ_ين` | `garminconnect.Garmin.delete_weigh_in` | دالة |
| `جارمينكونيكت_جارمين_احذف_ويغ_ينس` | `garminconnect.Garmin.delete_weigh_ins` | دالة |
| `جارمينكونيكت_جارمين_جلب_آخر_اكتيفيتي` | `garminconnect.Garmin.get_last_activity` | دالة |
| `جارمينكونيكت_جارمين_جلب_أقصى_ميتريكس` | `garminconnect.Garmin.get_max_metrics` | دالة |
| `جارمينكونيكت_جارمين_جلب_إحصاءات` | `garminconnect.Garmin.get_stats` | دالة |
| `جارمينكونيكت_جارمين_جلب_إحصاءات_اند_بودي` | `garminconnect.Garmin.get_stats_and_body` | دالة |
| `جارمينكونيكت_جارمين_جلب_ادابتيف_ترينينج_بلان_حسب_يد` | `garminconnect.Garmin.get_adaptive_training_plan_by_id` | دالة |
| `جارمينكونيكت_جارمين_جلب_ادهوك_تشالينجيس` | `garminconnect.Garmin.get_adhoc_challenges` | دالة |
| `جارمينكونيكت_جارمين_جلب_افيلابل_بادج_تشالينجيس` | `garminconnect.Garmin.get_available_badge_challenges` | دالة |
| `جارمينكونيكت_جارمين_جلب_افيلابل_بادجيس` | `garminconnect.Garmin.get_available_badges` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي` | `garminconnect.Garmin.get_activity` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_أنواع` | `garminconnect.Garmin.get_activity_types` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_بوير_ين_تيميزونيس` | `garminconnect.Garmin.get_activity_power_in_timezones` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_تيبيد_سبليتس` | `garminconnect.Garmin.get_activity_typed_splits` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_جير` | `garminconnect.Garmin.get_activity_gear` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_ديتيلس` | `garminconnect.Garmin.get_activity_details` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_سبليتس` | `garminconnect.Garmin.get_activity_splits` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_قسّم_سوماريس` | `garminconnect.Garmin.get_activity_split_summaries` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_هر_ين_تيميزونيس` | `garminconnect.Garmin.get_activity_hr_in_timezones` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_ويثير` | `garminconnect.Garmin.get_activity_weather` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتي_يكسيرسيس_سيتس` | `garminconnect.Garmin.get_activity_exercise_sets` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتيس` | `garminconnect.Garmin.get_activities` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتيس_حسب_تاريخ` | `garminconnect.Garmin.get_activities_by_date` | دالة |
| `جارمينكونيكت_جارمين_جلب_اكتيفيتيس_فوردات` | `garminconnect.Garmin.get_activities_fordate` | دالة |
| `جارمينكونيكت_جارمين_جلب_بادج_تشالينجيس` | `garminconnect.Garmin.get_badge_challenges` | دالة |
| `جارمينكونيكت_جارمين_جلب_بروجريس_سوماري_بيتوين_داتيس` | `garminconnect.Garmin.get_progress_summary_between_dates` | دالة |
| `جارمينكونيكت_جارمين_جلب_بريجنانسي_سوماري` | `garminconnect.Garmin.get_pregnancy_summary` | دالة |
| `جارمينكونيكت_جارمين_جلب_بريماري_ترينينج_ديفيك` | `garminconnect.Garmin.get_primary_training_device` | دالة |
| `جارمينكونيكت_جارمين_جلب_بلود_بريسور` | `garminconnect.Garmin.get_blood_pressure` | دالة |
| `جارمينكونيكت_جارمين_جلب_بودي_باتيري` | `garminconnect.Garmin.get_body_battery` | دالة |
| `جارمينكونيكت_جارمين_جلب_بودي_باتيري_يفينتس` | `garminconnect.Garmin.get_body_battery_events` | دالة |
| `جارمينكونيكت_جارمين_جلب_بودي_كومبوسيتيون` | `garminconnect.Garmin.get_body_composition` | دالة |
| `جارمينكونيكت_جارمين_جلب_بيرسونال_ريكورد` | `garminconnect.Garmin.get_personal_record` | دالة |
| `جارمينكونيكت_جارمين_جلب_ترينينج_بلان_حسب_يد` | `garminconnect.Garmin.get_training_plan_by_id` | دالة |
| `جارمينكونيكت_جارمين_جلب_ترينينج_بلانس` | `garminconnect.Garmin.get_training_plans` | دالة |
| `جارمينكونيكت_جارمين_جلب_ترينينج_ريدينيس` | `garminconnect.Garmin.get_training_readiness` | دالة |
| `جارمينكونيكت_جارمين_جلب_ترينينج_ستاتوس` | `garminconnect.Garmin.get_training_status` | دالة |
| `جارمينكونيكت_جارمين_جلب_جولس` | `garminconnect.Garmin.get_goals` | دالة |
| `جارمينكونيكت_جارمين_جلب_جولف_سكوريكارد` | `garminconnect.Garmin.get_golf_scorecard` | دالة |
| `جارمينكونيكت_جارمين_جلب_جولف_سوماري` | `garminconnect.Garmin.get_golf_summary` | دالة |
| `جارمينكونيكت_جارمين_جلب_جولف_شوت_بيانات` | `garminconnect.Garmin.get_golf_shot_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_جير` | `garminconnect.Garmin.get_gear` | دالة |
| `جارمينكونيكت_جارمين_جلب_جير_إحصاءات` | `garminconnect.Garmin.get_gear_stats` | دالة |
| `جارمينكونيكت_جارمين_جلب_جير_اكتيفيتيس` | `garminconnect.Garmin.get_gear_activities` | دالة |
| `جارمينكونيكت_جارمين_جلب_جير_ديفاولتس` | `garminconnect.Garmin.get_gear_defaults` | دالة |
| `جارمينكونيكت_جارمين_جلب_ديفيسيس` | `garminconnect.Garmin.get_devices` | دالة |
| `جارمينكونيكت_جارمين_جلب_ديفيك_آخر_وسيد` | `garminconnect.Garmin.get_device_last_used` | دالة |
| `جارمينكونيكت_جارمين_جلب_ديفيك_الارمس` | `garminconnect.Garmin.get_device_alarms` | دالة |
| `جارمينكونيكت_جارمين_جلب_ديفيك_سولار_بيانات` | `garminconnect.Garmin.get_device_solar_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_ديفيك_سيتينجس` | `garminconnect.Garmin.get_device_settings` | دالة |
| `جارمينكونيكت_جارمين_جلب_ديلي_ستيبس` | `garminconnect.Garmin.get_daily_steps` | دالة |
| `جارمينكونيكت_جارمين_جلب_ديلي_ويغ_ينس` | `garminconnect.Garmin.get_daily_weigh_ins` | دالة |
| `جارمينكونيكت_جارمين_جلب_راك_بريديكتيونس` | `garminconnect.Garmin.get_race_predictions` | دالة |
| `جارمينكونيكت_جارمين_جلب_رهر_يوم` | `garminconnect.Garmin.get_rhr_day` | دالة |
| `جارمينكونيكت_جارمين_جلب_رونينج_توليرانك` | `garminconnect.Garmin.get_running_tolerance` | دالة |
| `جارمينكونيكت_جارمين_جلب_ريسبيراتيون_بيانات` | `garminconnect.Garmin.get_respiration_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_سبو_2_بيانات` | `garminconnect.Garmin.get_spo2_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_ستريس_بيانات` | `garminconnect.Garmin.get_stress_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_ستشيدوليد_وركاوت_حسب_يد` | `garminconnect.Garmin.get_scheduled_workout_by_id` | دالة |
| `جارمينكونيكت_جارمين_جلب_ستشيدوليد_وركاوتس` | `garminconnect.Garmin.get_scheduled_workouts` | دالة |
| `جارمينكونيكت_جارمين_جلب_ستيبس_بيانات` | `garminconnect.Garmin.get_steps_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_سيكلينج_فتب` | `garminconnect.Garmin.get_cycling_ftp` | دالة |
| `جارمينكونيكت_جارمين_جلب_فلورس` | `garminconnect.Garmin.get_floors` | دالة |
| `جارمينكونيكت_جارمين_جلب_فول_اسم` | `garminconnect.Garmin.get_full_name` | دالة |
| `جارمينكونيكت_جارمين_جلب_فيتنيساج_بيانات` | `garminconnect.Garmin.get_fitnessage_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_كل_يوم_ستريس` | `garminconnect.Garmin.get_all_day_stress` | دالة |
| `جارمينكونيكت_جارمين_جلب_كل_يوم_يفينتس` | `garminconnect.Garmin.get_all_day_events` | دالة |
| `جارمينكونيكت_جارمين_جلب_لاكتات_ثريشولد` | `garminconnect.Garmin.get_lactate_threshold` | دالة |
| `جارمينكونيكت_جارمين_جلب_ليفيستيل_تسجيل_بيانات` | `garminconnect.Garmin.get_lifestyle_logging_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_مورنينج_ترينينج_ريدينيس` | `garminconnect.Garmin.get_morning_training_readiness` | دالة |
| `جارمينكونيكت_جارمين_جلب_مينستروال_بيانات_فور_تاريخ` | `garminconnect.Garmin.get_menstrual_data_for_date` | دالة |
| `جارمينكونيكت_جارمين_جلب_مينستروال_كاليندار_بيانات` | `garminconnect.Garmin.get_menstrual_calendar_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_نوتريتيون_ديلي_سيتينجس` | `garminconnect.Garmin.get_nutrition_daily_settings` | دالة |
| `جارمينكونيكت_جارمين_جلب_نوتريتيون_ديلي_فود_سجل` | `garminconnect.Garmin.get_nutrition_daily_food_log` | دالة |
| `جارمينكونيكت_جارمين_جلب_نوتريتيون_ديلي_ميلس` | `garminconnect.Garmin.get_nutrition_daily_meals` | دالة |
| `جارمينكونيكت_جارمين_جلب_نوم_بيانات` | `garminconnect.Garmin.get_sleep_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_نون_كومبليتيد_بادج_تشالينجيس` | `garminconnect.Garmin.get_non_completed_badge_challenges` | دالة |
| `جارمينكونيكت_جارمين_جلب_هرف_بيانات` | `garminconnect.Garmin.get_hrv_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_هيدراتيون_بيانات` | `garminconnect.Garmin.get_hydration_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_هيرت_راتيس` | `garminconnect.Garmin.get_heart_rates` | دالة |
| `جارمينكونيكت_جارمين_جلب_هيل_سكور` | `garminconnect.Garmin.get_hill_score` | دالة |
| `جارمينكونيكت_جارمين_جلب_وركاوت_حسب_يد` | `garminconnect.Garmin.get_workout_by_id` | دالة |
| `جارمينكونيكت_جارمين_جلب_وركاوتس` | `garminconnect.Garmin.get_workouts` | دالة |
| `جارمينكونيكت_جارمين_جلب_وسير_بروفيل` | `garminconnect.Garmin.get_user_profile` | دالة |
| `جارمينكونيكت_جارمين_جلب_وسير_سوماري` | `garminconnect.Garmin.get_user_summary` | دالة |
| `جارمينكونيكت_جارمين_جلب_وسيربروفيل_سيتينجس` | `garminconnect.Garmin.get_userprofile_settings` | دالة |
| `جارمينكونيكت_جارمين_جلب_ونيت_سيستيم` | `garminconnect.Garmin.get_unit_system` | دالة |
| `جارمينكونيكت_جارمين_جلب_ويغ_ينس` | `garminconnect.Garmin.get_weigh_ins` | دالة |
| `جارمينكونيكت_جارمين_جلب_ويكلي_ستريس` | `garminconnect.Garmin.get_weekly_stress` | دالة |
| `جارمينكونيكت_جارمين_جلب_ويكلي_ستيبس` | `garminconnect.Garmin.get_weekly_steps` | دالة |
| `جارمينكونيكت_جارمين_جلب_ويكلي_ينتينسيتي_دقائق` | `garminconnect.Garmin.get_weekly_intensity_minutes` | دالة |
| `جارمينكونيكت_جارمين_جلب_يرنيد_بادجيس` | `garminconnect.Garmin.get_earned_badges` | دالة |
| `جارمينكونيكت_جارمين_جلب_ين_بروجريس_بادجيس` | `garminconnect.Garmin.get_in_progress_badges` | دالة |
| `جارمينكونيكت_جارمين_جلب_ينبروجريس_فيرتوال_تشالينجيس` | `garminconnect.Garmin.get_inprogress_virtual_challenges` | دالة |
| `جارمينكونيكت_جارمين_جلب_ينتينسيتي_دقائق_بيانات` | `garminconnect.Garmin.get_intensity_minutes_data` | دالة |
| `جارمينكونيكت_جارمين_جلب_يندورانك_سكور` | `garminconnect.Garmin.get_endurance_score` | دالة |
| `جارمينكونيكت_جارمين_دونلود` | `garminconnect.Garmin.download` | دالة |
| `جارمينكونيكت_جارمين_دونلود_اكتيفيتي` | `garminconnect.Garmin.download_activity` | دالة |
| `جارمينكونيكت_جارمين_دونلود_وركاوت` | `garminconnect.Garmin.download_workout` | دالة |
| `جارمينكونيكت_جارمين_ريسوم_لوجين` | `garminconnect.Garmin.resume_login` | دالة |
| `جارمينكونيكت_جارمين_ريكويست_ريلود` | `garminconnect.Garmin.request_reload` | دالة |
| `جارمينكونيكت_جارمين_ستشيدول_وركاوت` | `garminconnect.Garmin.schedule_workout` | دالة |
| `جارمينكونيكت_جارمين_ضبط_اكتيفيتي_اسم` | `garminconnect.Garmin.set_activity_name` | دالة |
| `جارمينكونيكت_جارمين_ضبط_اكتيفيتي_نوع` | `garminconnect.Garmin.set_activity_type` | دالة |
| `جارمينكونيكت_جارمين_ضبط_بلود_بريسور` | `garminconnect.Garmin.set_blood_pressure` | دالة |
| `جارمينكونيكت_جارمين_ضبط_جير_افتراضي` | `garminconnect.Garmin.set_gear_default` | دالة |
| `جارمينكونيكت_جارمين_عدد_اكتيفيتيس` | `garminconnect.Garmin.count_activities` | دالة |
| `جارمينكونيكت_جارمين_كونيكتابي` | `garminconnect.Garmin.connectapi` | دالة |
| `جارمينكونيكت_جارمين_كونيكتويبروكسي` | `garminconnect.Garmin.connectwebproxy` | دالة |
| `جارمينكونيكت_جارمين_كويري_جارمين_جرافقل` | `garminconnect.Garmin.query_garmin_graphql` | دالة |
| `جارمينكونيكت_جارمين_لوجاوت` | `garminconnect.Garmin.logout` | دالة |
| `جارمينكونيكت_جارمين_لوجين` | `garminconnect.Garmin.login` | دالة |
| `جارمينكونيكت_جارمين_وبلود_اكتيفيتي` | `garminconnect.Garmin.upload_activity` | دالة |
| `جارمينكونيكت_جارمين_وبلود_رونينج_وركاوت` | `garminconnect.Garmin.upload_running_workout` | دالة |
| `جارمينكونيكت_جارمين_وبلود_سويمينج_وركاوت` | `garminconnect.Garmin.upload_swimming_workout` | دالة |
| `جارمينكونيكت_جارمين_وبلود_سيكلينج_وركاوت` | `garminconnect.Garmin.upload_cycling_workout` | دالة |
| `جارمينكونيكت_جارمين_وبلود_هيكينج_وركاوت` | `garminconnect.Garmin.upload_hiking_workout` | دالة |
| `جارمينكونيكت_جارمين_وبلود_والكينج_وركاوت` | `garminconnect.Garmin.upload_walking_workout` | دالة |
| `جارمينكونيكت_جارمين_وبلود_وركاوت` | `garminconnect.Garmin.upload_workout` | دالة |
| `جارمينكونيكت_جارمين_ونستشيدول_وركاوت` | `garminconnect.Garmin.unschedule_workout` | دالة |
| `جارمينكونيكت_جارمين_يمبورت_اكتيفيتي` | `garminconnect.Garmin.import_activity` | دالة |
| `جارمينكونيكت_فيت_فيت` | `garminconnect.fit.Fit` | دالة |
| `جارمينكونيكت_فيت_فيت_أساس_نوع` | `garminconnect.fit.FitBaseType` | دالة |
| `جارمينكونيكت_فيت_فيت_أساس_نوع_باك` | `garminconnect.fit.FitBaseType.pack` | دالة |
| `جارمينكونيكت_فيت_فيت_أساس_نوع_جلب_فورمات` | `garminconnect.fit.FitBaseType.get_format` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير` | `garminconnect.fit.FitEncoder` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_اكتب_ديفيك_معلومات` | `garminconnect.fit.FitEncoder.write_device_info` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_اكتب_ملف_كريتور` | `garminconnect.fit.FitEncoder.write_file_creator` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_اكتب_ملف_معلومات` | `garminconnect.fit.FitEncoder.write_file_info` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_اكتب_هيدير` | `garminconnect.fit.FitEncoder.write_header` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_بلود_بريسور` | `garminconnect.fit.FitEncoderBloodPressure` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_بلود_بريسور_اكتب_بلود_بريسور` | `garminconnect.fit.FitEncoderBloodPressure.write_blood_pressure` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_تيميستامب` | `garminconnect.fit.FitEncoder.timestamp` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_جلب_حجم` | `garminconnect.fit.FitEncoder.get_size` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_جيتفالوي` | `garminconnect.fit.FitEncoder.getvalue` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_ريكورد_هيدير` | `garminconnect.fit.FitEncoder.record_header` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_فينيش` | `garminconnect.fit.FitEncoder.finish` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_كرك` | `garminconnect.fit.FitEncoder.crc` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_ويغت` | `garminconnect.fit.FitEncoderWeight` | دالة |
| `جارمينكونيكت_فيت_فيت_ينكودير_ويغت_اكتب_ويغت_سكال` | `garminconnect.fit.FitEncoderWeight.write_weight_scale` | دالة |
| `جارمينكونيكت_كلينت_كلينت` | `garminconnect.client.Client` | دالة |
| `جارمينكونيكت_كلينت_كلينت_احذف` | `garminconnect.client.Client.delete` | دالة |
| `جارمينكونيكت_كلينت_كلينت_بوت` | `garminconnect.client.Client.put` | دالة |
| `جارمينكونيكت_كلينت_كلينت_بوست` | `garminconnect.client.Client.post` | دالة |
| `جارمينكونيكت_كلينت_كلينت_جلب_ابي_هيديرس` | `garminconnect.client.Client.get_api_headers` | دالة |
| `جارمينكونيكت_كلينت_كلينت_حمّل` | `garminconnect.client.Client.load` | دالة |
| `جارمينكونيكت_كلينت_كلينت_دومبس` | `garminconnect.client.Client.dumps` | دالة |
| `جارمينكونيكت_كلينت_كلينت_دونلود` | `garminconnect.client.Client.download` | دالة |
| `جارمينكونيكت_كلينت_كلينت_ريسوم_لوجين` | `garminconnect.client.Client.resume_login` | دالة |
| `جارمينكونيكت_كلينت_كلينت_ريكويست` | `garminconnect.client.Client.request` | دالة |
| `جارمينكونيكت_كلينت_كلينت_فرّغ` | `garminconnect.client.Client.dump` | دالة |
| `جارمينكونيكت_كلينت_كلينت_كونيكتابي` | `garminconnect.client.Client.connectapi` | دالة |
| `جارمينكونيكت_كلينت_كلينت_لوجين` | `garminconnect.client.Client.login` | دالة |
| `جارمينكونيكت_كلينت_كلينت_لودس` | `garminconnect.client.Client.loads` | دالة |
| `جارمينكونيكت_وركاوت_أساس_وركاوت` | `garminconnect.workout.BaseWorkout` | دالة |
| `جارمينكونيكت_وركاوت_أساس_وركاوت_إلى_قاموس` | `garminconnect.workout.BaseWorkout.to_dict` | دالة |
| `جارمينكونيكت_وركاوت_إنشاء_ريكوفيري_ستيب` | `garminconnect.workout.create_recovery_step` | دالة |
| `جارمينكونيكت_وركاوت_إنشاء_كرر_جمّع` | `garminconnect.workout.create_repeat_group` | دالة |
| `جارمينكونيكت_وركاوت_إنشاء_كولدون_ستيب` | `garminconnect.workout.create_cooldown_step` | دالة |
| `جارمينكونيكت_وركاوت_إنشاء_وارموب_ستيب` | `garminconnect.workout.create_warmup_step` | دالة |
| `جارمينكونيكت_وركاوت_إنشاء_ينتيرفال_ستيب` | `garminconnect.workout.create_interval_step` | دالة |
| `جارمينكونيكت_وركاوت_تارجيت_نوع` | `garminconnect.workout.TargetType` | دالة |
| `جارمينكونيكت_وركاوت_تارجيت_نوع_موديل` | `garminconnect.workout.TargetTypeModel` | دالة |
| `جارمينكونيكت_وركاوت_رونينج_وركاوت` | `garminconnect.workout.RunningWorkout` | دالة |
| `جارمينكونيكت_وركاوت_سبورت_نوع` | `garminconnect.workout.SportType` | دالة |
| `جارمينكونيكت_وركاوت_سبورت_نوع_موديل` | `garminconnect.workout.SportTypeModel` | دالة |
| `جارمينكونيكت_وركاوت_ستروك_نوع_موديل` | `garminconnect.workout.StrokeTypeModel` | دالة |
| `جارمينكونيكت_وركاوت_ستيب_نوع` | `garminconnect.workout.StepType` | دالة |
| `جارمينكونيكت_وركاوت_سويمينج_وركاوت` | `garminconnect.workout.SwimmingWorkout` | دالة |
| `جارمينكونيكت_وركاوت_سيكلينج_وركاوت` | `garminconnect.workout.CyclingWorkout` | دالة |
| `جارمينكونيكت_وركاوت_شرط_نوع` | `garminconnect.workout.ConditionType` | دالة |
| `جارمينكونيكت_وركاوت_فيتنيس_يكويبمينت_وركاوت` | `garminconnect.workout.FitnessEquipmentWorkout` | دالة |
| `جارمينكونيكت_وركاوت_كرر_جمّع` | `garminconnect.workout.RepeatGroup` | دالة |
| `جارمينكونيكت_وركاوت_مولتي_سبورت_وركاوت` | `garminconnect.workout.MultiSportWorkout` | دالة |
| `جارمينكونيكت_وركاوت_نهاية_شرط_موديل` | `garminconnect.workout.EndConditionModel` | دالة |
| `جارمينكونيكت_وركاوت_هيكينج_وركاوت` | `garminconnect.workout.HikingWorkout` | دالة |
| `جارمينكونيكت_وركاوت_والكينج_وركاوت` | `garminconnect.workout.WalkingWorkout` | دالة |
| `جارمينكونيكت_وركاوت_وركاوت_سيجمينت` | `garminconnect.workout.WorkoutSegment` | دالة |
| `جارمينكونيكت_وركاوت_يكسيكوتابل_ستيب` | `garminconnect.workout.ExecutableStep` | دالة |
| `جارمينكونيكت_وركاوت_يكويبمينت_نوع_موديل` | `garminconnect.workout.EquipmentTypeModel` | دالة |
| `جارمينكونيكت_يكسيبتيونس_جارمين_كونيكت_اوثينتيكاتيون_خطأ` | `garminconnect.exceptions.GarminConnectAuthenticationError` | دالة |
| `جارمينكونيكت_يكسيبتيونس_جارمين_كونيكت_تو_كثير_ريكويستس_خطأ` | `garminconnect.exceptions.GarminConnectTooManyRequestsError` | دالة |
| `جارمينكونيكت_يكسيبتيونس_جارمين_كونيكت_كونيكتيون_خطأ` | `garminconnect.exceptions.GarminConnectConnectionError` | دالة |
| `جارمينكونيكت_يكسيبتيونس_جارمين_كونيكت_ينفاليد_ملف_فورمات_خطأ` | `garminconnect.exceptions.GarminConnectInvalidFileFormatError` | دالة |
| `جارمينكونيكت_DATE_فورمات_REGEX` | `garminconnect.DATE_FORMAT_REGEX` | ثابت |
| `جارمينكونيكت_DATE_فورمات_STR` | `garminconnect.DATE_FORMAT_STR` | ثابت |
| `جارمينكونيكت_MAX_اكتيفيتي_LIMIT` | `garminconnect.MAX_ACTIVITY_LIMIT` | ثابت |
| `جارمينكونيكت_MAX_هيدراتيون_ML` | `garminconnect.MAX_HYDRATION_ML` | ثابت |
| `جارمينكونيكت_فيت_فيت_هيدير_SIZE` | `garminconnect.fit.Fit.HEADER_SIZE` | ثابت |
| `جارمينكونيكت_فيت_فيت_ينكودير_FILE_TYPE` | `garminconnect.fit.FitEncoder.FILE_TYPE` | ثابت |
| `جارمينكونيكت_فيت_فيت_ينكودير_LMSG_TYPE_FILE_INFO` | `garminconnect.fit.FitEncoder.LMSG_TYPE_FILE_INFO` | ثابت |
| `جارمينكونيكت_فيت_فيت_ينكودير_LMSG_TYPE_FILE_كريتور` | `garminconnect.fit.FitEncoder.LMSG_TYPE_FILE_CREATOR` | ثابت |
| `جارمينكونيكت_فيت_فيت_ينكودير_LMSG_TYPE_ديفيك_INFO` | `garminconnect.fit.FitEncoder.LMSG_TYPE_DEVICE_INFO` | ثابت |
| `جارمينكونيكت_فيت_فيت_ينكودير_بلود_بريسور_LMSG_TYPE_BLOOD_بريسور` | `garminconnect.fit.FitEncoderBloodPressure.LMSG_TYPE_BLOOD_PRESSURE` | ثابت |
| `جارمينكونيكت_فيت_فيت_ينكودير_ويغت_LMSG_TYPE_ويغت_SCALE` | `garminconnect.fit.FitEncoderWeight.LMSG_TYPE_WEIGHT_SCALE` | ثابت |
| `جارمينكونيكت_كلينت_DI_GRANT_TYPE` | `garminconnect.client.DI_GRANT_TYPE` | ثابت |
| `جارمينكونيكت_كلينت_DI_TOKEN_URL` | `garminconnect.client.DI_TOKEN_URL` | ثابت |
| `جارمينكونيكت_كلينت_HAS_CFFI` | `garminconnect.client.HAS_CFFI` | ثابت |
| `جارمينكونيكت_كلينت_HAS_UA_GEN` | `garminconnect.client.HAS_UA_GEN` | ثابت |
| `جارمينكونيكت_كلينت_IOS_LOGIN_UA` | `garminconnect.client.IOS_LOGIN_UA` | ثابت |
| `جارمينكونيكت_كلينت_IOS_SSO_كلينت_ID` | `garminconnect.client.IOS_SSO_CLIENT_ID` | ثابت |
| `جارمينكونيكت_كلينت_IOS_سيرفيك_URL` | `garminconnect.client.IOS_SERVICE_URL` | ثابت |
| `جارمينكونيكت_كلينت_LOGIN_DELAY_MAX_S` | `garminconnect.client.LOGIN_DELAY_MAX_S` | ثابت |
| `جارمينكونيكت_كلينت_LOGIN_DELAY_MIN_S` | `garminconnect.client.LOGIN_DELAY_MIN_S` | ثابت |
| `جارمينكونيكت_كلينت_بورتال_SSO_سيرفيك_URL` | `garminconnect.client.PORTAL_SSO_SERVICE_URL` | ثابت |
| `جارمينكونيكت_كلينت_بورتال_SSO_كلينت_ID` | `garminconnect.client.PORTAL_SSO_CLIENT_ID` | ثابت |
| `جارمينكونيكت_كلينت_ديسكتوب_USER_AGENT` | `garminconnect.client.DESKTOP_USER_AGENT` | ثابت |
| `جارمينكونيكت_كلينت_موبيل_SSO_USER_AGENT` | `garminconnect.client.MOBILE_SSO_USER_AGENT` | ثابت |
| `جارمينكونيكت_كلينت_موبيل_SSO_سيرفيك_URL` | `garminconnect.client.MOBILE_SSO_SERVICE_URL` | ثابت |
| `جارمينكونيكت_كلينت_موبيل_SSO_كلينت_ID` | `garminconnect.client.MOBILE_SSO_CLIENT_ID` | ثابت |
| `جارمينكونيكت_كلينت_ناتيف_API_USER_AGENT` | `garminconnect.client.NATIVE_API_USER_AGENT` | ثابت |
| `جارمينكونيكت_كلينت_ناتيف_X_جارمين_USER_AGENT` | `garminconnect.client.NATIVE_X_GARMIN_USER_AGENT` | ثابت |
| `جارمينكونيكت_كلينت_ويدجيت_DELAY_MAX_S` | `garminconnect.client.WIDGET_DELAY_MAX_S` | ثابت |
| `جارمينكونيكت_كلينت_ويدجيت_DELAY_MIN_S` | `garminconnect.client.WIDGET_DELAY_MIN_S` | ثابت |
| `جارمينكونيكت_وركاوت_TYPE_تشيكينج` | `garminconnect.workout.TYPE_CHECKING` | ثابت |
| `جارمينكونيكت_وركاوت_تارجيت_نوع_HEART_RATE` | `garminconnect.workout.TargetType.HEART_RATE` | ثابت |
| `جارمينكونيكت_وركاوت_تارجيت_نوع_NO_تارجيت` | `garminconnect.workout.TargetType.NO_TARGET` | ثابت |
| `جارمينكونيكت_وركاوت_تارجيت_نوع_OPEN` | `garminconnect.workout.TargetType.OPEN` | ثابت |
| `جارمينكونيكت_وركاوت_تارجيت_نوع_POWER` | `garminconnect.workout.TargetType.POWER` | ثابت |
| `جارمينكونيكت_وركاوت_تارجيت_نوع_SPEED` | `garminconnect.workout.TargetType.SPEED` | ثابت |
| `جارمينكونيكت_وركاوت_تارجيت_نوع_كادينك` | `garminconnect.workout.TargetType.CADENCE` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_MULTI_SPORT` | `garminconnect.workout.SportType.MULTI_SPORT` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_OTHER` | `garminconnect.workout.SportType.OTHER` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_رونينج` | `garminconnect.workout.SportType.RUNNING` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_سويمينج` | `garminconnect.workout.SportType.SWIMMING` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_سيكلينج` | `garminconnect.workout.SportType.CYCLING` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_فيتنيس_يكويبمينت` | `garminconnect.workout.SportType.FITNESS_EQUIPMENT` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_هيكينج` | `garminconnect.workout.SportType.HIKING` | ثابت |
| `جارمينكونيكت_وركاوت_سبورت_نوع_والكينج` | `garminconnect.workout.SportType.WALKING` | ثابت |
| `جارمينكونيكت_وركاوت_ستيب_نوع_REST` | `garminconnect.workout.StepType.REST` | ثابت |
| `جارمينكونيكت_وركاوت_ستيب_نوع_ريكوفيري` | `garminconnect.workout.StepType.RECOVERY` | ثابت |
| `جارمينكونيكت_وركاوت_ستيب_نوع_كرر` | `garminconnect.workout.StepType.REPEAT` | ثابت |
| `جارمينكونيكت_وركاوت_ستيب_نوع_كولدون` | `garminconnect.workout.StepType.COOLDOWN` | ثابت |
| `جارمينكونيكت_وركاوت_ستيب_نوع_وارموب` | `garminconnect.workout.StepType.WARMUP` | ثابت |
| `جارمينكونيكت_وركاوت_ستيب_نوع_ينتيرفال` | `garminconnect.workout.StepType.INTERVAL` | ثابت |
| `جارمينكونيكت_وركاوت_شرط_نوع_HEART_RATE` | `garminconnect.workout.ConditionType.HEART_RATE` | ثابت |
| `جارمينكونيكت_وركاوت_شرط_نوع_POWER` | `garminconnect.workout.ConditionType.POWER` | ثابت |
| `جارمينكونيكت_وركاوت_شرط_نوع_TIME` | `garminconnect.workout.ConditionType.TIME` | ثابت |
| `جارمينكونيكت_وركاوت_شرط_نوع_ديستانك` | `garminconnect.workout.ConditionType.DISTANCE` | ثابت |
| `جارمينكونيكت_وركاوت_شرط_نوع_كادينك` | `garminconnect.workout.ConditionType.CADENCE` | ثابت |
| `جارمينكونيكت_وركاوت_شرط_نوع_كالوريس` | `garminconnect.workout.ConditionType.CALORIES` | ثابت |
| `جارمينكونيكت_وركاوت_شرط_نوع_يتيراتيونس` | `garminconnect.workout.ConditionType.ITERATIONS` | ثابت |
