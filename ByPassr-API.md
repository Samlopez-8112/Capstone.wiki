The ByPassr API is made to make all project data accessible through a live Firebase REST backend. It connects directly to Firestore and exposes four organized endpoints; (safe-routes, construction, crime-zones, and reviews) that return structured JSON data used by the mobile app. These routes let the app display safe navigation options, nearby construction or crime alerts, and community feedback in real time. The backend runs entirely on Firebase Cloud Functions with automatic deployment, scalability, and data security handled by the Firebase ecosystem.

In future projects, this API can serve as a ready-made foundation for any safety oriented application. As it uses standard REST endpoints and Firebase infrastructure, any mobile or web client can easily connect to it, making the app's backend a reusable, expandable service layer for future projects.

Developers can extend it by adding new things such as weather hazards or traffic updates; or by integrating predictive analytics and AI-based alerts.

- https://api-zkckvg7x7a-uc.a.run.app/: Confirms that your Firebase REST API is live and lists all available endpoints (/safe-routes, /construction, /crime-zones, /reviews) 
- https://api-zkckvg7x7a-uc.a.run.app/construction: Returns a list of current or active construction zones with location coordinates and project details.
- https://api-zkckvg7x7a-uc.a.run.app/safe-routes: Provides routes and paths that have been marked as safe for travel by the system or users.
- https://api-zkckvg7x7a-uc.a.run.app/crime-zones: Displays nearby crime-prone areas, including crime type and severity, based on latitude/longitude filters.
- https://api-zkckvg7x7a-uc.a.run.app/reviews: Shows user-submitted ratings and feedback about different routes, zones, or overall app experience.