IAS HOSTEL MANAGEMENT SYSTEM
OFFLINE / PHONE-ONLY DATABASE EDITION

WHAT THIS ZIP CONTAINS
- Android-friendly mobile web app (PWA) with offline app shell
- Principal login: 9999999999 / 123456
- Warden login: 8888888888 / 123456
- Only Principal can register/delete students
- Student photo, name, admission number, contact number, course/year, room number
- Morning Study Hour, Afternoon Study Hour and College Going attendance
- Outing requests and Warden review
- Home requests, Warden verification and Principal final approval
- Attendance CSV export
- Full JSON backup and restore, including photos
- No email, no student login, no fee module

IMPORTANT: THIS IS NOT AN APK
This ZIP contains a PWA website/app source. A ZIP file cannot be installed as an APK directly. It must be hosted over HTTPS and then installed as a PWA, or packaged with an Android build service/tool.

PHONE-ONLY DATABASE
All student records, photos, attendance and permission requests are stored in IndexedDB inside the browser/app storage on the phone where you use it. No Firebase, cloud database, or external database is used.
Principal and Warden can use the same data only if they both use the SAME phone and SAME browser/app installation. A second phone has a separate, empty database. Data may be lost if Chrome/site storage is cleared, app data is cleared, or the phone is reset. Use Reports > Backup All Data regularly and keep the JSON backup in a safe place. Restore it from Reports > Restore Backup.

HOW TO HOST IT FREE USING GITHUB PAGES FROM AN ANDROID PHONE
You do not need to own a website or know a website URL beforehand. GitHub Pages will create a free HTTPS URL for you.
1. On your Android phone, download this ZIP and extract it using Files > Downloads > ZIP > Extract.
2. Open Chrome and visit https://github.com/ . Create a free account or sign in.
3. On GitHub, tap + (or the menu) > New repository.
4. Repository name: ias-hostel. Choose Public. Tap Create repository.
5. Open the new repository. Choose Add file > Upload files.
6. Open the extracted ias_hostel_app folder in your phone's file picker. Upload the CONTENTS of that folder (index.html, manifest.json, sw.js, icon-192.png, icon-512.png, README.txt). Make sure index.html is at the repository root, not buried inside another folder.
7. Tap Commit changes.
8. In the repository, open Settings > Pages.
9. Under Build and deployment, choose Deploy from a branch. Branch: main. Folder: / (root). Tap Save.
10. Wait a few minutes and refresh Settings > Pages. GitHub will show a URL similar to https://YOUR-USERNAME.github.io/ias-hostel/ . This is your new HTTPS app address; use the exact URL GitHub shows.
11. Open that URL in Chrome on your Android phone. Wait for the app to load once while online.
12. Chrome menu (three dots) > Install app or Add to Home screen > Install. The IAS Hostel icon will appear on your phone.
13. Open IAS Hostel from the home-screen icon. After the first successful load, its app shell can open offline.

HOW TO USE
- Principal: 9999999999 / 123456
- Warden: 8888888888 / 123456
- Principal registers students first.
- Warden marks attendance and handles permission workflow.
- Principal gives final approval for home requests.
- In Reports, use Backup All Data to save a JSON backup. Use Restore Backup to restore it.

SECURITY WARNING
These are demo credentials built into this sample. They are not secure production authentication. Anyone who knows them and can open the app on this phone may access the app. Do not use for sensitive/official student records until proper device lock, strong authentication, encryption, backup, audit and institutional approval controls are implemented. Do not publish sensitive student data in the repository; this repository should contain only the app files, never your backup JSON.

OFFLINE LIMITATION
GitHub Pages is only used to download/serve the app files. Student records remain on the phone in IndexedDB. Records do not sync between different phones. The app needs an internet connection for the first visit/install and to load updated app files; after caching, core screens work offline.
