- Full text search, αξιοποιώντας τις λειτουργίες που προσφέρει η PostgreSQL με το ts vector datatype.
- Δημιουργία background service που συγχρονίζει τη βάση δεδομένων μας με το TMDB API. Η βάση μας έχει ~10 χιλιάδες ταινίες και ~90 χιλιάδες προσωπικότητες και συνεχώς αυξάνονται.
- Δημιουργία συστήματος authentication με JWT και δυνατότητα εισόδου χρήστη στο σύστημα μας, απο πολλές συσκευές ταυτόχρονα.
- Σχεδίαση αυτοματοποιήμενης υποδομής (CI, continuous integration) σε δύο branch το **master** ([Staging Environment][ieemdb-stage]) και στο **develop** ([Dev Environment][ieemdb-dev])





[ieemdb-dev]: https://ieemdb-dev.azurewebsites.net/
[ieemdb-stage]: https://ieemdb-stage.azurewebsites.net/