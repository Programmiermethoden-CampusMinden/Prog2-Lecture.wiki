## Repos

1. Vorlesungs-Repo (public):  [PM-Lecture](https://github.com/PM-Dungeon/PM-Lecture)
2. Vorgabe-Repo (public): [Assignment-Stubs](https://github.com/PM-Dungeon/Assignment-Stubs)
3. Musterlösungs-Repo (private): [Homework-Solutions](https://github.com/PM-Dungeon/Homework-Solutions) (Konzept-Aufgaben) und [Dungeon-Solutions](https://github.com/PM-Dungeon/Dungeon-Solutions) (Dungeon-Aufgaben)


## Idee
Die Konzept-Blätter liegen in PM-Lecture unter `markdown/assignments/pool_concept/sheetXX/`. Diese Blätter sind über die `data/schedule.yaml` mit festen Abgabefristen versehen. 

Um bei der Zuordnung der konkreten Aufgaben zu den Blättern/Abgaben flexibler zu sein, wird  in PM-Lecture unter `markdown/assignments/pool_concept/` ein weiterer Unterordner `tasks/` angelegt. Dort werden die Aufgaben als Markdown-Schnipsel gesammelt und per Hugo-Referenz in den Konzept-Blättern und damit der Webseite eingebunden.

Die Vorgaben werden in Assignment-Stubs gesammelt und für die Studis bereitgestellt.

Die Lösungen werden in Homework-Solutions gesammelt und für die Tutoren bereitgestellt.

Es ist darauf zu achten, dass die verschiedenen Repos manuell synchron gehalten werden müssen:
- Aufgaben in Homework-Solutions mit PM-Lecture synchron halten
- Vorgaben in Homework-Solutions mit Assignment-Stubs synchron halten 
- Unterordner `aufgabe/vorgabe/` und `aufgabe/loesung/` in Homework-Solutions synchron halten


## Workflow Tutoren (Erstellung der Aufgaben)

Die Tutoren erstellen für die Aufgaben im Musterlösungs-Repo eine Aufgabenstellung (Markdown), eine Vorgabe und eine Musterlösung und stimmen diese Artefakte im Musterlösungs-Repo über einen Pull-Request ab.

Nach dem Merge des PR im Musterlösungs-Repo gehen die Markdown-Schnipsel (Aufgaben) per Pull-Request in das Lecture-Repo (1) und die Vorgaben (Code) per Pull-Request in das Vorgabe-Repo (2).

Bitte darauf achten, dass sich jeder das entsprechende Ticket im Lecture-Repo zuweist und dass die PRs im Musterlösungs-Repo, im Vorgabe-Repo und im Lecture-Repo mit dem Ticket verlinkt werden. Für die "`fixes #123`" muss man bei Repo-übergreifenden Sachen am besten die URL des PR aus der Browserzeile kopieren und statt "`#123`" einsetzen.

### Namenskonventionen 

Wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" heisst, dann heisst 
-   der **neue Branch "`konzept_junit_basics`"**, und entsprechend 
-   der **PR "Add: Konzeptaufgabe JUnit Basics"**. 
(Branch-Name: Leerzeichen werden durch einen Unterstrich ersetzt, Kommas und der Text "Konzeptaufgabe: " weggelassen und alle Zeichen auf Kleinschreibung umgestellt.)

### Markdown-Schnipsel für die Konzept-Aufgaben

Für die Übertragung der Aufgabe in das Lecture-Repo erstellt jeder Tutor einen Branch in PM-Lecture (ausgehend vom aktuellen `master`) plus einen Pull-Request (vom neuen Feature-Branch zurück in den `master` im Lecture-Repo).

In diesem PR stellen die Tutoren ihre Aufgabe als Markdowndatei im Ordner `markdown/assignments/pool_concept/tasks/` zum Mergen bereit. Die **Namenskonvention** ist dabei wieder **"`junit_basics.md`"**, wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" ist. 

Der PR wird von den Erstellern zum **Review an @cagix und @AMatutat** und zum weiteren **Bearbeiten(!) an @cagix** zugewiesen. In PM-Lecture werden die PR durch @cagix gemergt.


### Aufbau der Markdown-Textschnipsel

Die Aufgabenschnipsel haben folgenden Aufbau:

```markdown
Text Text Text 

Code ...

```

Also **direkt der Aufgabentext** (bei **80 bis 90 Zeichen umgebrochen**) und ein Zeilenumbruch am Dateiende.

Wenn Überschriften im Text zur Gliederung verwendet werden, bitte Stufe 3 `###` und größer verwenden.
Durch die Einbindung wird direkt über den Text eine Überschrift Stufe 2 `##` mit der Beschreibung
und den Punkten gesetzt.


### Vorgaben für die Konzept-Aufgaben

Für die Übertragung der Vorgaben für die Studis in Assignment-Stubs erstellt jeder Tutor einen Branch in Assignment-Stubs (ausgehend vom aktuellen `master`) plus einen Pull-Request (vom neuen Feature-Branch zurück in den `master` in Assignment-Stubs).

In diesem PR stellen die Tutoren ihre Vorgaben (Java-Sourcecode, JUnit-Tests, evtl. weitere Artefakte) in einem neuen Ordner (Top-Level) zum Mergen bereit. Die Namenskonvention ist dabei wieder "`junit_basics/`", wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" ist. 

Wir nutzen nicht die Standard-Maven-/-Gradle-Ordnerstruktur, sondern vereinfacht **`<aufgabe>/src/` für die Java-Sourcen** und **`<aufgabe>/test/` für die JUnit-Testfälle**.

Der PR wird von den Erstellern zum **Review an @cagix und @AMatutat** und zum weiteren **Bearbeiten(!) an @AMatutat** zugewiesen. In Assignment-Stubs werden die PR durch @AMatutat gemergt.


### Musterlösung für die Konzept-/Dungeon-Aufgaben

Für die Erstellung der Musterlösung in Homework-Solutions oder Dungeon-Solution erstellt jeder Tutor einen Branch in Homework-Solutions oder Dungeon-Solutions (ausgehend vom aktuellen `master`) plus einen Pull-Request (vom neuen Feature-Branch zurück in den `master`).

In diesem PR stellen die Tutoren ihre Lösung plus die Aufgabe und Vorgaben für die Konzept-Aufgaben in einem neuen Ordner (Top-Level) `aufgabe/` zum Mergen bereit. Die Namenskonvention für den Ordner `aufgabe/` ist dabei wieder "`junit_basics/`", wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" ist. 

In diesem Ordner gibt es eine weitere Struktur: `<aufgabe>/aufgabe.md`, `<aufgabe>/vorgabe/`, `<aufgabe>/loesung/`. Bezogen auf das Beispiel wäre dies `junit_basics/aufgabe.md`, `junit_basics/vorgabe/`, `junit_basics/loesung/`.

In Dungeon-Solutions wird dagegen in einer Ordner-Struktur analog zum Desktop-Repo gearbeitet (d.h. `code/desktop/...`) und passende Packages genutzt.

Der PR wird von den Erstellern zum **Review an @cagix und @AMatutat** und zum weiteren **Bearbeiten(!) an @AMatutat** zugewiesen. In Homework-Solutions und Dungeon-Solutions werden die PR durch @AMatutat oder @Tobias321 gemergt.

**Hinweis**: Auch wenn es gegen das Single-Source-of-Information-Prinzip verstößt, sollen für die Lösung alle Artefakte gemeinsam eingecheckt werden (Aufgabe, Vorgabe, Lösung)! Dadurch hat man für eine Aufgabe alles an einer Stelle und entsprechend mehr/leichteren Überblick. Nachteilig ist, dass man manuell die Vorgabe- und Lecture-Repos synchron halten muss.


## Workflow Core-Team

Das Core-Team kann die Aufgabenschnipsel in den Konzeptaufgaben so einbinden:


```markdown
---
type: assignment
title: "Wuppie"
author: "Andre Matutat (FH Bielefeld)"
points:
weight: 1
hidden: true
---


## Aufgabe 1

`[Wuppie]({{<ref "/assignments/pool_concept/tasks/wuppie" >}})`{=markdown}

## Aufgabe 2

`[Wuppie]({{<ref "/assignments/pool_concept/tasks/wuppie" >}})`{=markdown}

## Aufgabe 3

`[Wuppie]({{<ref "/assignments/pool_concept/tasks/wuppie" >}})`{=markdown}
```

Damit werden entsprechende Links auf die Schnipsel erstellt. 

**Anmerkung**: Eigentlich war geplant, die Einbindung als echtes Include mittels des `include`- Shortcodes zu machen: `{{% include "assignments/pool_concept/tasks/fluppie.md" "false" %}}`. Da Pandoc aber mit der (für sämtliche anderen Markdowndateien wichtigen) Option `--self-contained` aufgerufen wird, schreibt es einen (leeren) YAML-Header in die Schnipsel. Da diese dann direkt in die Aufgaben-Seite kopiert werden, sorgt dies für zwei horizontale Striche. Man müsste das Makefile so ergänzen, dass die Aufgabenschnipsel nicht mit Pandoc bearbeitet werden, was durch die Komplexität des Makefiles aber etwas Zeit braucht.


## Workflow Extern (Studis)

Die Studis erstellen Issues im Vorgabe- oder Lecture-Repo. Dort wird der Fix erstellt (Vorgaben, Aufgabenstellung) und anschließend ins Musterlösungsrepo kopiert.
