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

Die Aufgabe plus Vorgabe plus Musterlösung wird in https://github.com/PM-Dungeon/Homework-Solutions (private) in Themenbranches erstellt und durch @cagix und @AMatutat gereviewt. Nach dem Merge (durch @AMatutat) wird die Aufgabe per PR ins Lecture-Repo übertragen (assign+review @cagix) und die Vorgaben analog per PR ins Vorgabe-Repo (assign+review @AMatutat). Dort dann jeweils noch ein kurzes Review zum Abgleich (Vollständigkeit, Korrektheit), aber keine Entwicklung mehr.

Wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" heisst, dann heisst 
-   der **neue Branch "`konzept_junit_basics`"**, und entsprechend 
-   der **PR "Add: Konzeptaufgabe JUnit Basics"**. 
(Branch-Name: Leerzeichen werden durch einen Unterstrich ersetzt, Kommas und der Text "Konzeptaufgabe: " weggelassen und alle Zeichen auf Kleinschreibung umgestellt.)


Ordnerstruktur:
```
aufgabe/
|-- aufgabe.md
|-- vorgabe/
|   `-- src/
|       `-- fluppie.java
`-- loesung
    `-- src
        |-- wuppie.java
        `-- fluppie.java
```

Die Namenskonvention für den Ordner `aufgabe/` ist dabei "`junit_basics/`", wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" ist. In den Unterordnern `loesung` und `vorgabe` nutzen wir nicht die Standard-Maven-/-Gradle-Ordnerstruktur, sondern vereinfacht **`<aufgabe>/src/` für die Java-Sourcen** und **`<aufgabe>/test/` für die JUnit-Testfälle**. Es werden auch keine `.gitignore` oder Buildskripte eingecheckt (außer sie werden für das Erzeugen von Vorgabeteilen benötigt).

Der PR wird von den Erstellern zum **Review an @cagix und @AMatutat** und zum weiteren **Bearbeiten(!) an @AMatutat** zugewiesen. In Homework-Solutions und Dungeon-Solutions werden die PR durch @AMatutat oder @Tobias321 gemergt.

Nach dem Merge des PR im Musterlösungs-Repo verteilen die jeweiligen Ersteller 
1. die Markdown-Schnipsel (Aufgaben) per Pull-Request in das Lecture-Repo (Zuweisung an @cagix) im Ordner `markdown/assignments/pool_concept/tasks/` als **"`junit_basics.md`"** (wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" ist), und 
2. die Vorgaben (Code: Inhalt des Ordner `vorgabe/`) per Pull-Request in das Vorgabe-Repo (Zuweisung an @AMatutat) im Ordner  **"`junit_basics/`"** (wenn das bearbeitete Ticket "Konzeptaufgabe: JUnit Basics" ist).

**Hinweis**: Auch wenn es gegen das Single-Source-of-Information-Prinzip verstößt, sollen für die Lösung alle Artefakte gemeinsam eingecheckt werden (Aufgabe, Vorgabe, Lösung)! Dadurch hat man für eine Aufgabe alles an einer Stelle und entsprechend mehr/leichteren Überblick. Nachteilig ist, dass man manuell die Vorgabe- und Lecture-Repos synchron halten muss.

Bitte darauf achten, dass sich jeder das entsprechende Ticket im Lecture-Repo zuweist und dass die PRs im Musterlösungs-Repo, im Vorgabe-Repo und im Lecture-Repo mit diesem Ticket verlinkt werden: für die "`fixes #123`" in den PRs muss man bei Repo-übergreifenden Sachen am besten die URL des Tickets aus der Browserzeile kopieren und statt "`#123`" einsetzen.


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
