---
title: Kathedrale und Shitbürgertum in Lean
author: Johannes Drever (mit Claude)
date: 2026-11-30
tags: Lean, Theoriemorphismen, "#Maschinenraun"
description: 'Beispiel-Prompt und Antwort: Wie hängen Poschardts Shitbürgertum und Moldbugs Kathedrale zusammen? Drei Ergebnisse aus einer Formalisierung in Lean 4.'
---

> Poschardt Analysen klingen wie 'die Kathedrale' von Modlbug. Kannst du bitte
> zeigen, wie diese Ansichten zusammenhängen?

Der Eindruck stimmt zum Teil. Man kann aber genauer sagen, *wo* die beiden
übereinstimmen und wo nicht. Dafür haben wir beide Theorien getrennt in Lean
aufgeschrieben ([drever/suessmause](https://github.com/drever/suessmause)) und
dann geprüft, ob sich die eine in die andere übersetzen lässt. Drei Ergebnisse:

# 1. Der Kern ist derselbe: Eine Gruppe bestimmt, was als Konsens gilt

Bei Moldbug (Axiom K4):

```lean
konsens_def : ∀ t i, konsens t i ↔ ∀ a, kathedrale a → vertritt a t i
```

Bei Poschardt (Axiom P1):

```lean
hegemonie : ∀ t i, zeitgeist t i ↔ ∀ a, shitbuerger a → vertritt a t i
```

In Worten: Eine Idee ist zum Zeitpunkt `t` herrschende Meinung genau dann,
wenn die tonangebende Gruppe sie vertritt. Ersetzt man „Kathedrale“ durch
„Shitbürgertum“ und „Konsens“ durch „Zeitgeist“, wird aus dem einen Satz der
andere. Lean bestätigt das: In der Übersetzung ist Poschardts P1 *wörtlich*
Moldbugs K4 (`hegemonie := M.konsens_def`).

Eine Einschränkung gehört dazu: Beide Formeln sagen „*jedes* Mitglied der
Gruppe“. Poschardt schreibt im Buch vorsichtiger, etwa von „weite[n] Teile[n]“
und „nahezu alle[n] Amtskirchen“. Unsere Formalisierung ist hier strenger als
der Text. Das ist ein Punkt, an dem man sie angreifen kann und soll.

# 2. Beide kennen die nachgebenden Konservativen, erklären sie aber verschieden

Moldbug nennt sie „Outer Party“, Poschardt „Bückbürger“. In Lean lässt sich
beweisen: Aus Moldbugs Annahmen folgt, dass *jeder* Konservative, der eine
machtfördernde Idee nicht teilt, sie irgendwann trotzdem vertritt, also im
Sinne Poschardts zum Bückbürger wird:

```lean
theorem konservativ_ohne_ueberzeugung_bueckt
    (hk : M.konservativ a) (he : M.ermaechtigt i) (hu : ¬ B.ueberzeugt a i) :
    (interpretation M B).bueckbuerger a
```

Der Beweis braucht aber etwas, das Moldbug nicht liefert. Moldbug kennt keine
innere Überzeugung und keine Feigheit. Diese Begriffe müssen als
**Brückenannahmen** von außen hinzukommen:

```lean
structure Bruecke (M : Moldbug.Theorie) where
  ueberzeugt : M.Akteur → M.Idee → Prop                 -- B1
  feige      : M.Akteur → Prop                          -- B2
  motiv      : ∀ a, bueckIn M ueberzeugt a → feige a    -- B3
```

Das ist der eigentliche Unterschied. Bei Moldbug ist das Nachgeben
*strukturell unvermeidlich*. Bei Poschardt ist es ein *Charakterfehler*, den
man vermeiden könnte. Am Wort „bücken“ sieht man das nicht, in Lean steht es
schwarz auf weiß.

# 3. Bei der Frage, ob das Ganze umkehrbar ist, trennen sich die beiden

Moldbug nimmt einen „Ratchet“ an: Was einmal Konsens ist, bleibt Konsens.

```lean
ratchet : ∀ t i, konsens t i → konsens (t + 1) i
```

Poschardts Axiome erzwingen das nicht. Lean findet ein Gegenmodell, in dem
der Zeitgeist wieder verschwindet:

```lean
theorem zeitgeist_nicht_monoton :
    ∃ (P : Theorie) (t : Nat) (i : P.Idee),
      P.zeitgeist t i ∧ ¬ P.zeitgeist (t + 1) i
```

Das passt zum Buch. Poschardt fordert, das „Shitbürgertum“ müsse „eingehegt“
werden, also etwas, das bei Moldbug nicht vorgesehen ist. Den Ratchet schreibt
er eher dem Milieu selbst zu, das glaube, ewig zu herrschen.

# Was das zeigt und was nicht

Die Strukturen sind eng verwandt. Ob Poschardt Moldbug gelesen hat, sagt die
Formalisierung nicht. Eine Erklärung ohne direkte Übernahme liegt nahe: Beide
Strukturen finden sich schon 1975 bei Helmut Schelsky („Die Arbeit tun die
anderen“), und zwar *beide* Erklärungen des Nachgebens gleichzeitig. In Lean
lassen sich Moldbug und Poschardt in Schelsky übersetzen, und die
Übersetzungen passen zusammen (Satz `dreieck`).

Wer anderer Meinung ist, muss nicht über Gesinnungen streiten. Er kann auf
eine Zeile zeigen und sagen: „Dieses Axiom gibt den Text falsch wieder.“ Dann
ändert man die Zeile, und `lake build` zeigt, welche Folgerungen noch halten.
