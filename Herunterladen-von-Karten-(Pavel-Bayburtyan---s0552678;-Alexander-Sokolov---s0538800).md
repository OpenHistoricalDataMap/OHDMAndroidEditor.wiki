**Task-Beschreibung**

In OHDMAndroidEditor muss die Möglichkeit der Offline-Nutzung anbieten. Dafür muss eine `DownloadActivity` implementiert werden. Die Activity wird über Menu zugänglich sein. Der User erhält die Möglichkeit, die Region, die er offline nutzen möchte, auszuwählen und Download starten.

Donloadvorgang wird mithilfe von `DownloadManager` implementiert werden. Der User muss über den Downloadfortschritt benachrichtigt werden. Dafür wird `AsyncTask` verwendet. Außerdem vermuten wir, dass wir eine Art `FileManager` noch implementieren müssen. 