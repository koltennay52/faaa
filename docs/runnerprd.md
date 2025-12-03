__📄 Product Requirements Document \(Interview\-Style\)__

__Product: Fitness Activity Analytics App \(FA³\)__

__Goal: Replicate paywalled Strava\-style analytics for users of Garmin, COROS, and Suunto watches__

__1\. Introduction__

__Interviewer:__ What problem are we trying to solve?  
__Product Owner:__ Many fitness\-watch users rely on Strava or Garmin Connect for tracking their performance and analyzing their activities\. However, some of the most valuable analytics features — such as heatmaps, race predictions, and detailed cumulative statistics — are hidden behind subscription paywalls\. Our app aims to give users access to these insights without forcing them into another subscription\.

__Interviewer:__ Why is this the right time to build this?  
__Product Owner:__ The number of users migrating between watch ecosystems \(Garmin, COROS, Suunto\) is increasing, yet analytics remain fragmentary and locked behind brand\-specific platforms\. The availability of FIT files gives us a standardized source of activity data across multiple brands\. There's also rising demand for open, accessible fitness analytics tools\.

__2\. Product Vision & Goals__

__Interviewer:__ What is the product vision?  
__Product Owner:__ To create a cross\-platform fitness analytics application that empowers athletes with deep insights — heatmaps, predictions, and cumulative data — without subscriptions or vendor lock\-in\.

__Interviewer:__ What goals should we achieve?  
__Product Owner:__

- Provide intuitive, high\-value analytics from FIT files\.
- Offer Strava\-level insights without subscription costs\.
- Support users across Garmin, COROS, and Suunto ecosystems\.
- Deliver customizable, interactive visualizations\.

__3\. Target Users & Personas__

__Interviewer:__ Who are the primary users?  
__UX Lead:__

- __Primary Persona:__  
__Data\-Driven Runner \(“Alex”\)__
	- Age 22–45
	- Regularly runs with a Garmin/COROS/Suunto watch
	- Wants insights beyond what their watch manufacturer provides
	- Frustrated by paywalling of Strava heatmaps and training analytics
- __Secondary Persona:__  
__Cross\-Training Athlete \(“Jamie”\)__
	- Triathlete / cyclist / hiker
	- Interested in multi\-sport data aggregation
	- Uses multiple devices/platforms

__Interviewer:__ What user problems are we solving?  
__UX Lead:__

- “I want a heatmap of everywhere I've run/hiked/biked without having to subscribe to Strava\.”
- “I want race predictions \(5K → Marathon\) based on my real activities, not generic formulas\.”
- “I want to see cumulative statistics — total distance, elevation, time — across all my activities\.”
- “I want a simple tool that just works with FIT files, regardless of watch brand\.”

__4\. User Stories / Use Cases__

__Interviewer:__ What are the key user stories?  
__Product Manager:__

- *As a runner, I want to upload my FIT files so I can visualize my activities on an interactive heatmap\.*
- *As a runner, I want the app to predict my race times \(5K → Marathon\) based on my historical running data\.*
- *As a user, I want cumulative stats across all my activities so I can track progress over time\.*
- *As a multi\-sport athlete, I want the app to categorize different types of activities automatically\.*
- *As a user, I want the system to process activities quickly and reliably\.*

__Interviewer:__ Any edge cases?  
__Product Manager:__

- Invalid or corrupted FIT files
- Missing GPS data \(e\.g\., treadmill runs\)
- Activities with pauses or gaps
- Very long activities \(ultra\-running, multi\-day\)
- Uploading large batches of historical activities

__5\. Product Scope__

__Interviewer:__ What’s in scope for the first version?  
__Engineering Lead \(In Scope\):__

- FIT file parsing \(Garmin/COROS/Suunto\)
- Activity heatmap generation using GPS coordinates
- Race prediction using performance models \(e\.g\., VO2max proxies, speed\-distance relationships\)
- Cumulative statistics dashboard:
	- Total distance
	- Total time
	- Total elevation gain
	- Activity count
- Filtering by date range, activity type
- Clean, modern UI for data visualization

__Interviewer:__ What’s explicitly out of scope?  
__Engineering Lead \(Out of Scope\):__

- Real\-time activity sync from watch vendors’ APIs \(V2\)
- Social networking features \(likes, comments, following\)
- Training plans or coaching
- Detailed physiological metrics \(HRV, anaerobic threshold, etc\.\)

__6\. Functional Requirements__

__Interviewer:__ What capabilities must the product have?  
__Engineering Lead:__

1. __FIT File Upload & Parsing__
	- Users can upload individual FIT files or batch uploads\.
	- The system extracts GPS, timestamps, pace, distance, heart rate, and other standard fields\.
2. __Heatmap Visualization__
	- Interactive map overlay showing frequency\-weighted GPS traces\.
	- Filters for date range and activity type\.
3. __Race Prediction Engine__
	- Predict 5k, 10k, Half\-Marathon, Marathon times\.
	- Use historical pace/HR/speed curves to estimate performance\.
4. __Cumulative Stats Dashboard__
	- Summaries displayed via graphs, charts, and cards\.
	- Totals, averages, and trends over time\.
5. __User Interface__
	- Web\-based UI
	- Mobile responsive design

__7\. Non\-Functional Requirements__

__Interviewer:__ What constraints do we need to meet?  
__Engineering Lead:__

- __Performance:__ Parse and display results for a single FIT file within 5 seconds\.
- __Scalability:__ Handle 10,000\+ activities per user \(ultra athletes\)\.
- __Security:__ All data processed locally or with secure, encrypted storage\.
- __Privacy:__ No sharing of user data; no social layer\.
- __Accessibility:__ WCAG 2\.1 AA compliant\.
- __Compatibility:__ Accept FIT files from at least Garmin, COROS, Suunto\.

__8\. Success Metrics / KPIs__

__Interviewer:__ How will we measure success?  
__Product Owner:__

- __Upload Success Rate:__ 98% uncorrupted FIT files parsed successfully\.
- __Heatmap Usage:__ 70%\+ of active users view heatmaps monthly\.
- __Prediction Accuracy:__ Race predictions within ±5–10% of actual times\.
- __User Adoption:__ 10k monthly active users in year one\.
- __Conversion Metric:__ % of users who upload more than 20 historic activities\.

__9\. Dependencies & Risks__

__Interviewer:__ What are the main dependencies?  
__Engineering Lead:__

- FIT parsing libraries
- Mapping/visualization frameworks \(Leaflet, Mapbox, etc\.\)
- Hosting/infrastructure environment

__Interviewer:__ Any risks?  
__Engineering Lead:__

- FIT format inconsistencies across watch brands
- Heavy geospatial processing could cause performance issues
- Users uploading massive historical datasets \(multi\-year logs\)
- Possible legal constraints on using map tiles \(Mapbox licensing\)

__10\. Timeline & Milestones__

__Interviewer:__ What's the rollout plan?  
__Project Manager:__  
__Phase 1 — Core Parsing & Stats \(4–6 weeks\)__

- FIT file ingestion
- Cumulative stats dashboard

__Phase 2 — Heatmaps \(4–6 weeks\)__

- GPS trace processing
- Heatmap UI \+ filters

__Phase 3 — Race Prediction Engine \(6–8 weeks\)__

- Model development
- Accuracy testing \+ validation

__Phase 4 — Beta Launch \(2 weeks\)__

- User testing
- Bug fixing
- Documentation

__✔️ If you'd like, I can:__

- Turn this PRD into an __engineering technical specification__
- Generate __wireframes__ for the heatmaps, dashboard, and race prediction screens
- Create a __go\-to\-market one\-pager__
- Build a __detailed timeline/Gantt chart__

Just tell me what you'd like next\!

