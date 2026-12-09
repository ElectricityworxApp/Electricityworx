# Electricityworx

EW App for the Fibre Division: risk assessments, A55s, vehicle and MEWP checks, install quality audits, IST inspections, H&S audits, the safety folder and learning events.

The whole app is `index.html`. Logins and records are kept in Firebase (project `electricityworxapp`), and the app keeps working without signal and sends changes when it's back online.

`firestore.rules` is a copy of the security rules published in the Firebase console. If you change them, paste the new version into Firestore → Rules too.

Safety folder documents are not kept in this repository, because it is public. A manager uploads the safety folder zip in the app.
