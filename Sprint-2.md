<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 2 – App Implementation</h1>
<p><strong>Course:</strong> ISIS-3510: Construcción de Aplicaciones Móviles
<strong>Team Name:</strong> MOVILES-Sec1-G17-ISIS3510
<strong>Team Members:</strong> Andrés Charry, Sebastian Rodriguez, Juan Cardenas, Santiago Prieto, Julian Gonzalez, Juan Hernandez
<strong>Repository Link:</strong> https://github.com/MOVILES-Sec1-G17-ISIS3510/UniandesSport-Flutter
<strong>Deadline:</strong> March 14th, 2025</p>
<hr>
<h1>1. Business Questions (BQs)</h1>
<blockquote>
<p>All BQs are carried forward from Sprint 1. Implementation status below reflects evidence from the current repository codebase.</p>
</blockquote>

ID | Business Question | Type | Implementation Status
-- | -- | -- | --
BQ1 | What is the daily count of unique users interacting with each specific sport category (Soccer, Running, etc.)? | Type 1 | Partial. Sport search signals are registered in the backend via Cloud Function, but daily aggregation tables are not yet present in this repository.
BQ2 | What is the daily count of successful event registrations across all sport categories? | Type 1 | Partial. Transactional registration records and participant count updates exist in Firestore; a dedicated daily analytics table is not yet implemented.
BQ3 | What is the most frequently scheduled sport by the user in their training and coaching history? | Type 2 | Implemented. The Home screen uses inferred user preferences (inferredPreferences) to personalize and rank recommended events by sport affinity.
BQ4 | What is the conversion percentage of automated notifications into effective tournament registrations? | Type 2 | Not evidenced in this repository for Sprint 2.
BQ5 | How much time has elapsed since the last coaching or tutoring session for users with an upcoming tournament or challenge? | Type 2 | Not evidenced in this repository for Sprint 2.
BQ6 | What is the available capacity of upcoming tournaments within the sport categories the user interacts with most? | Type 2 | Partial. The system manages available spots and validates capacity at registration time via a Firestore transaction.

</body></html><!--EndFragment-->
</body>
</html>