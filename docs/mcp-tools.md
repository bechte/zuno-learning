# Zuno-MCP-Werkzeuge

Die Verbindung verwendet den bestehenden Remote-MCP. Die aktuelle Werkzeugliste und Eingabeschemas kommen zur Laufzeit von Zuno; diese Datei ist nur eine workflow-orientierte Kurzreferenz.

Kurs- und Kartenverwaltung: `get_learning_profiles`, `get_active_courses`, `get_all_courses`, `get_course_information`, `get_cards`, `create_course`, `update_course`, `delete_course`, Hierarchiewerkzeuge sowie Kartenwerkzeuge. Für Kartenseiten gehören `upload_card_image` und `upload_card_audio` dazu.

## Kartenmedien

- `upload_card_image` speichert ein Bild auf der Vorder- oder Rückseite einer bestehenden Karte. Unterstützt werden JPG, PNG und WebP bis 5 MB und maximal 4096 × 4096 Pixel.
- `upload_card_audio` speichert MP3-Audio auf einer Kartenseite, maximal 10 MB.
- Beide Werkzeuge erwarten `card_id`, `side` (`front` oder `back`) und `data_base64`. Sie erfordern beim verbundenen MCP-Client die Freigabe **Inhalte verwalten** sowie die Zuno-Berechtigung zum Bearbeiten des Kurses. Die Eingabe muss echtes Base64 der Datei sein, kein Dateipfad oder eine Data-URL.
- Ein erfolgreicher Upload gibt eine geschützte MCP-Medien-URL zurück. Kartenlese-Werkzeuge liefern für vorhandene Medien `front_image_url`, `back_image_url`, `front_audio_url` und/oder `back_audio_url`. Zum Abruf die URL mit dem OAuth-Bearer-Token des verbundenen MCP-Clients aufrufen; die Freigabe **Inhalte lesen** und der aktuelle Zugriff auf die Karte werden erneut geprüft.
- Ein Foto, das als Quelle für die Kartenerkennung dient, wird dadurch nicht automatisch als Kartenbild gespeichert. Nur wenn der Nutzer das Foto zusätzlich als Kartenmedium verwenden möchte, den passenden Upload für eine bestehende Karte ausführen.

## TTS und hochgeladenes Audio

Es gibt kein MCP-Werkzeug zum direkten Anfordern oder Starten einer TTS-Erzeugung. Wird der Text oder die Lesefassung einer Kartenseite geändert, kann Zuno vorhandenes angefordertes TTS für diese Seite nach den normalen Zuno-Regeln erneuern. Ein neu angelegter Kartentext allein löst keine TTS-Erzeugung aus. Hochgeladenes Audio hat Vorrang und wird bei Textänderungen nicht durch TTS ersetzt.

Lernen: `get_cards_for_learning` gibt einen einzelnen Lernschwung zurück. Nach Abschluss sendet der Client alle beantworteten Karten zusammen mit genau einem Aufruf von `submit_learning_results`; übersprungene Karten werden ausgelassen. Wiederholtes Senden zählt als erneutes Lernen.

Kartenanlage: `create_cards` nimmt maximal 2.000 Karten und verlangt `allow_partial`. Für vollständige Importe verwenden die Skills `allow_partial=false`. Bei Fehlern den ganzen Stapel korrigieren, bevor erneut gesendet wird. Der Server dedupliziert nicht.

Details und Berechtigungen richten sich nach der aktuellen Zuno-MCP-Spezifikation; diese Entwicklungsreferenz wird nicht in die installierte Plugin-Runtime kopiert.
