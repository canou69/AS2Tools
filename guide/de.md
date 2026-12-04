[Français](fr.md) · [English](en.md) · **Deutsch** · [Русский](ru.md) · [Українська](uk.md)

# AS2Tools: einen Mod Schritt für Schritt reparieren

Diese Anleitung zeigt das Hauptfenster und seine Symbole und danach, wie ein alter Men-of-War-Mod repariert wird, damit er in Assault Squad 2 funktioniert. Das Beispiel ist Pegasus Bridge.

## Das Hauptfenster

![AS2Tools: einen Mod Schritt für Schritt reparieren](images/de/1-carte.png)

1. **Arbeitsmod**: der Mod, den du reparierst.
2. Die Datei `mod.info` lesen und bearbeiten (Name und Beschreibung des Mods).
3. Der Inhalt des Mods: Karten, Missionen, Dateien.
4. Einzelheiten zum ausgewählten Element.
5. **Aktualisieren**: die Dateien des Mods neu einlesen.
6. **Letzter Fehler**: den letzten Absturz des Spiels oder des Editors erklären.
7. **Einstellungen…**: die Einstellungen von AS2Tools.
8. **Neuer Mod…**: einen leeren Mod erstellen.

## Die Symbole

| | | |
|:-:|:-:|---|
| **A** | <picture><img src="icones/E890.png" width="24" alt=""></picture> | **Karte öffnen** oder **Mission öffnen**: den Inhalt lesen und Auffälligkeiten beheben. |
| **B** | <picture><img src="icones/E768.png" width="24" alt=""></picture> | **In GEM testen**: GEM, den Editor des Spiels, starten und den Pfad der Karte kopieren. Öffne in GEM die Karte mit F2 und dann die Mission mit F3. |
| **C** | <picture><img src="icones/E73E.png" width="24" alt=""></picture> | **In GEM überprüfen**: prüfen, ob die richtige Karte geöffnet ist. Gib vorher `v_dumpDialogsToFile` in die GEM-Konsole ein. |
| **D** | <picture><img src="icones/E71B.png" width="24" alt=""></picture> | **Pfad kopieren**: den Pfad der Karte oder Mission kopieren. |
| **E** | <picture><img src="icones/E8C8.png" width="24" alt=""></picture> | **Karte kopieren** oder **Mission kopieren**. |
| **F** | <picture><img src="icones/E74D.png" width="24" alt=""></picture> | **Karte löschen** oder **Mission löschen**: Sie kommt in den Papierkorb des Mods. |
|  | <picture><img src="icones/E72E.png" width="24" alt=""></picture> | Schreibgeschützt: Das Element gehört zum Spiel und kann nicht geändert werden. |
|  | <picture><img src="icones/E767.png" width="24" alt=""></picture> | **Abspielen**: einen Ton anhören. |
|  | <picture><img src="icones/E89A.png" width="24" alt=""></picture> | **Mit Basisspiel vergleichen**: das Bild des Mods neben dem des Spiels ansehen. |
|  | <picture><img src="icones/E70F.png" width="24" alt=""></picture> | Das Element daneben bearbeiten oder ersetzen. |
|  | <picture><img src="icones/E72C.png" width="24" alt=""></picture> | Die Diagnose der Mission erneut ausführen. |

## Einen Mod reparieren

> [!IMPORTANT]
> Kopiere den Ordner deines Mods, bevor du anfängst.

### 1. Die Mission öffnen

Wähle deinen Mod unter **Arbeitsmod**, klicke auf **Missionen** und dann auf das Auge neben der Mission, die du reparieren möchtest.

### 2. Die Auffälligkeiten lesen

![AS2Tools: einen Mod Schritt für Schritt reparieren](images/de/2-mission.png)

1. Alles, was die Mission verwendet und was in Assault Squad 2 fehlt.
2. Die Auffälligkeiten sind nach Priorität sortiert. Beginne mit der ersten und klicke auf einen blauen Namen.
3. Nach deinen Korrekturen startet diese Schaltfläche die Prüfungen erneut.

### 3. Fehlendes ersetzen

Ist die Liste zu klein, vergrößere das Fenster oder verschiebe die Trennlinien zwischen den Bereichen.

![AS2Tools: einen Mod Schritt für Schritt reparieren](images/de/3-remplacer.png)

1. Wähle einen Ersatz. ✓: Er passt. ✕: Ihm fehlt, was in Klammern steht.
2. Vergleiche Original und Ersatz in 3D.
3. **Überall ersetzen**: die Änderung in der ganzen Mission vornehmen.
4. **Original übernehmen**: das Original aus einem anderen Men-of-War-Spiel kopieren, das auf deinem PC installiert ist. Diese Funktion ist experimentell.
5. **Gesamte Men-of-War-Reihe**: auch in den anderen Spielen nach einem Ersatz suchen.

### 4. Prüfen oder rückgängig machen

![AS2Tools: einen Mod Schritt für Schritt reparieren](images/de/4-fait.png)

1. Was gerade geändert wurde. Die Originaldateien bleiben im Papierkorb des Mods.
2. **Letzte Änderung rückgängig machen**: einen Schritt zurückgehen.

### 5. Inventare erleichtern

Öffne **Einheiten** und wähle einen Soldaten aus.

![AS2Tools: einen Mod Schritt für Schritt reparieren](images/de/5-inventaire.png)

1. Klicke auf einen Gegenstand. Mit Umschalt oder Strg wählst du mehrere aus und entfernst sie mit **Löschen**.
2. **Anzahl**: wie viele Gegenstände dieser Art der Soldat trägt.
3. **Anwenden auf**: nur dieser Soldat oder alle desselben Typs.
4. **Speichern**: die Änderung in die Mission schreiben.

### 6. Die Mission ausprobieren

Klicke auf **In GEM testen**. War die Mission in GEM schon geöffnet, lade sie neu.

Stürzt das Spiel ab, kehre zu AS2Tools zurück und klicke auf **Letzter Fehler**. Die Ursache wird erklärt, und **Öffnen und beheben** führt, wenn möglich, direkt zum fehlerhaften Element.
