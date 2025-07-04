Welcome to the SudokuImageGeneration wiki!


Woche1:
* Paul: Vergleich CSP/SAT
* Basti: Regeln für partielle Sudokus (wo müssen wie viele Felder sein?, ...)
* Sammy: Frontend (4x4, 6x6, 9x9): Eingabe von Feldern, Ausgabe von erzeugtem partiellen Sudoku, Ausgabe von ausgefüllten Sudoku (Lösung)
* Hannes: Umsortierung der Sudokus, Möglichkeiten erste Spalte

Woche2:
* Paul: Zeiten überprüfen, Rust machen
* Basti: Schnittstelle zwischen Frontend und Backend, Latex Dokument für Dokumentation
* Sammy: Output machen, Ladescreen, Übergabeliste + Modus und Größe
* Hannes: Auf 4x4 und 6x6 erweitern und festlegen der Werte der ersten Zeile und Spalte

Woche3:
* Paul: in Rust machen, Zeiten ausweiten
* Basti: Schnittstelle
* Sammy: Logik mit reinbringen, keine widersprüchliche Sudoku, mindestens 17 Hinweise, 2 pro Dreierblock an Spalte und Zeile
* Hannes: randomisiertes Backtracking

Woche4:
* Paul: in Rust implementieren, (Zeiten auswerten)
* Basti: Schnittstelle
* Sammy: Anzeigen was das Problem ist, Kommentare, optimieren
* Hannes: Kommentare, Funktion was Frontend als Übergabe hat

Woche5:
* Paul: Doku, Implementierung optimieren, Zusammenbringen von Hannes und Pauls Code
* Basti: Doku, auch für dein Ding am Anfang mit ein paar Referenzen, Schnittstelle fertig machen
* Sammy: Doku!, Frontend fertig machen
* Hannes: Doku, Testen um Wahrscheinlichkeiten zu berechnen für eindeutige Sudokus abhängig von der Anzahl der Hinweise

Woche6: 
* Paul: Doku!!, Threads??, Main aufräumen
* Basti: deinen Doku Teil erweitern, Schnittstelle mit Funktion calculate_solution()
* Sammy: Button mit Sudoku-Regeln, dynamisch, mit Farben experimentieren, Doku!
* Hannes: 17 Hinweisen testen, Wahrscheinlichkeiten berechnen, Doku

Woche7:
* Paul & Hannes: GitHub for large files, nochmal testen auf Eindeutigkeit, Zeilen und Spaltenvertauschungen rückgängig machen, Am Ende zufällig eine der 9! verschiedenen Zahlenpermutationen draufhauen
* Basti: Cuda Threads wie ist der Zugriff geregelt auf Dateien? Im Notfall 10 einzelne Dateien
* Sammy: richtige Ausgabe, boolean, Bieber, Grid auf Solution hauen

Woche8:
* Sammy: richtige Ausgabe, boolean, Bieber, Grid auf Solution hauen
* Paul & Hannes: GitHub for large files, 9! verschiedene Zahlenpermutationen, 17er runterladen und anschauen
* Basti: Cuda einbauen => mit Paul und Hannes besprechen

Woche 16.06:
* Paul: Schwierigkeit
* Sammy: Frontend fixen(alle Punkte von unten)
* Basti: Kuda Threads
* Hannes: thread_calculation Funktion, Bild eingeben

***


* warum so speichern wenn wir es eh parsen✅
* Frontendausgabe (Grid draufhauen, was passiert bei None?)
* 4 und 6
* Kuda
* Schwierigkeiten
* Selber auffüllen
* Lösungen verbessern um so Quadrate zu entfernen✅
* Bildeingabe und daraufhin Sudoku erstellen
* Fehler bei +1✅


***
Frontend:
* Fehlerfall betrachten: None, es soll weitere Eingabe möglich sein und nicht so eine komische Fehlermeldung kommen (es ist ja kein wirklicher Fehler)
* Ausgabe die Zahlen hervorheben: entweder dicker und größer oder Feld leicht grauen, oder beides
* bei Zahleneingabe mit Pfeilen durchnavigieren können
* Output PDF bearbeiten, muss schöner aussehen und volle Lösung auch dazu
* Änderungs-Zahl fixen: wenn man zwischen den Modi wechselt setzt sich die Zahl nicht zurück, dadurch kann man Sudokus losschicken die zu wenige Zahlen haben
* Sudokus werden abgeschickt, wenn noch Felder rot sind, also du testest nur auf die Anzahl der gesamten Hinweise
* Während der Berechnung Eingabe sperren✅

Jeder: das bisher gemachte in die Doku schreiben!!!

Frage:
Validierung(z.B. ob mindestens 20 Felder angeklickt sind) in Frontend schon machen und direkt Feedback geben oder erst im Backend machen?
* Website über Uni hosten, sollen wir das anvisieren und wenn ja wie machen wir das mit der Sicherheit?