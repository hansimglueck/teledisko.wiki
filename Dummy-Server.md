Sie können ganz einfach einen Test-Server aufsetzen, der eine statische "Hallo Welt" Webseite ausliefert, indem Sie Python und das Modul `http.server` verwenden. Gehen Sie dazu wie folgt vor:

1. Öffnen Sie die Kommandozeile auf Ihrem Computer.

2. Navigieren Sie zu dem Verzeichnis, in dem Sie die statische Webseite speichern möchten.

3. Erstellen Sie eine HTML-Datei mit dem Namen `index.html` und fügen Sie den folgenden Code ein:

```html
<!DOCTYPE html>
<html>
<head>
	<title>Hallo Welt</title>
</head>
<body>
	<h1>Hallo Welt</h1>
</body>
</html>
```

4. Geben Sie den folgenden Befehl in der Kommandozeile ein, um den Python-Test-Server zu starten:

```bash
python -m http.server
```

5. Öffnen Sie einen Webbrowser und geben Sie die Adresse `http://localhost:8000` in die Adressleiste ein.

6. Sie sollten die "Hallo Welt" Webseite sehen. 

Alternativ können Sie auch einen anderen Port angeben, indem Sie eine Portnummer an den Befehl anhängen, z.B.:

```bash
python -m http.server 8080
```

Dann können Sie die Webseite mit der Adresse `http://localhost:8080` öffnen.