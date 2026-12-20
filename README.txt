# Home Paint Library

A small installable web app for recording rooms, room photos, paint surfaces, color details and multiple paint-can photos.

## Put it on your iPhone
This folder must be hosted on an HTTPS website before iOS can install it as a proper Home Screen web app. The easiest no-code route is:
1. Create a private GitHub repository.
2. Upload all files in this folder to the repository root.
3. In the repository, open Settings → Pages.
4. Choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. When GitHub Pages provides the HTTPS address, open it in Safari on your iPhone.
6. Tap Share → Add to Home Screen → Add.

If the repository is public, the app files are public, but your paint records/photos are not uploaded there: they stay in the browser's local IndexedDB storage on your device.

## Important storage note
Records and images are stored locally in the browser on the device where you add them. They do not automatically sync to another phone or computer. Use Backup regularly to download a JSON backup. Use Restore backup to import it on another device. Keep backups somewhere safe.

## Included
- Add, edit and delete rooms
- Add multiple room photos
- Add multiple paint records per room
- Track surface, color name, SW number, brand, product, sheen, base/formula, application, date, quantity and notes
- Attach multiple paint-can photos to each paint record
- Search room and paint details
- Export and restore a full backup
- Offline app shell after first successful load

This is a first version; no Sherwin-Williams account integration or automatic color recognition is included.
