Since most of the watch logic is being executed in the background when the app is not open, Cobble also has background flutter side. All code in the [background](https://github.com/pebble-dev/mobile-app/tree/master/lib/background) folder is executed in the separate isolate.

How background works:

1. When user opens app normally, `BackgroundSetupControl().setupBackground` is called. This sends method reference of the `main_background` to the native side via Flutter. Native saves that reference.
2. When background service of the app starts by the native side, separate flutter instance is created and previously-saved reference to the [main_background](https://github.com/pebble-dev/mobile-app/blob/master/lib/background/main_background.dart) is executed.
3. `main_background` registers all needed pigeon callbacks
4. Whenever some event that needs processing occurs (for example when user changes his/hers calendar and needs sync), native sends pigeon to the background Flutter instance.

Notes:

* Background instance is completely isolated from the UI flutter instance. No variables or object instances are shared.
* To send messages from UI to background isolate, UI must send a pigeon to the native which then proxies the message back to the background isolate
* Due to [SQLite's spotty support for multiple isolates](https://github.com/tekartik/sqflite/blob/2474ee295f101808a55a93e6a3e2d42d46cb9366/sqflite/doc/usage_recommendations.md#isolates), database is **read-only** from the UI isolate. If UI needs to change the database it needs to send a message to the background isolate through above mentioned process and then background isolate updates the DB accordingly.