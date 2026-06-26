# Willkommen im [Wiki](https://de.wikipedia.org/wiki/Wiki) der [Userscripts](https://en.wikipedia.org/wiki/Userscript) für [STANDARD](https://www.derstandard.at/)-Foren!

Möchtest Du Dich erkenntlich zeigen?

<a href="https://www.buymeacoffee.com/Dark_Matters" ><img src="https://img.buymeacoffee.com/button-api/?text=Ja, ich möchte Danke sagen&emoji=❤️&slug=Dark_Matters&button_colour=5F7FFF&font_colour=ffffff&font_family=Poppins&outline_colour=000000&coffee_colour=FFDD00" alt="Ja, ich möchte Danke sagen"/></a>

***

Folgende Scripte sind derzeit verfügbar:

* ### [derStandard-Forum - Klappe auf (KLAU)](https://raw.githubusercontent.com/derstandard-forum/userscripts/refs/heads/main/ShowAllPagesAndAnswers.user.js)

  Zeige in STANDARD-Foren wirklich alle Seiten und Antworten an, ohne manuell auf die entsprechenden Schaltflächen klicken/tippen zu müssen.
  
  Beachte: Bei Foren mit sehr vielen Kommentaren kann die Ausführung dieses Scripts einige Zeit dauern und das Navigieren und Editieren auf der Seite währenddessen verlangsamen!

* ### [derStandard Forum Popularity Sorter](https://raw.githubusercontent.com/dasuppan/der-standard-forum-popularity-sorter/refs/heads/main/der-standard-forum-popularity-sorter.js)

  Bringt die Sortierung nach _Plus_ / _Minus_ in Foren wieder zurück.

  ![Bild: Sortieren nach _Plus_ / _Minus_](https://i.imgur.com/bc3zJrS.png)

* ### [derStandard-Artikel - Sprungelemente einfügen (SPE)](https://github.com/derstandard-forum/userscripts/raw/refs/heads/main/InsertJumpElements.user.js)

  Springe via Schaltflächen direkt von und zu:

  * Titel eines Artikels
  * Forum¹
  * Kommentareingabe¹

    ¹ Dazu gibt es die Option: &nbsp; ☐ _Automatisch_ [funktioniert derzeit nur im Firefox!].

  Weiters:

  * Entferne den `#posting...`-Anker aus der Seitenadresse, um dann von der Anzeige eines Threads zur Anzeige aller Threads zu gelangen.

    Dazu gibt es die Optionen, die danach ausgeführt werden:

    | &nbsp; ◯ _Seite neu laden_ &nbsp; ◯ _Zur Diskussion_ &nbsp; ◯ _Neuer Kommentar_ &nbsp; ◯ _Nix tun_ |
    | :- |

  * Zeige die Mitteilungen an Dich an.

    Info: Vor oder nach dem Klick scrollen, bis das Kopfzeilen-Popup erscheint. Danach erscheint die Liste mit den Mitteilungen an Dich.

  Screenshots:

   ![Bild: Schaltflächen beim Artikeltitel](https://i.imgur.com/9QQJY57.png)

   ![Bild: Schaltflächen beim Forum](https://i.imgur.com/pxV0oZJ.png)

   ![Bild: Schaltflächen bei der Kommentareingabe](https://i.imgur.com/qcScFaQ.png)

  Falls beim ersten Aufruf einer Seite nicht alle Schaltflächen erscheinen, dauerte das Laden der Seite zu lange. Wenn Du die Seite mit ⭮ oder F5 aktualisierst, sollte alles da sein (da dann die meisten Daten schon im lokalen Browser-Cache liegen).

### In Arbeit

  &#9989; Du kannst [an einer Umfrage teilnehmen](https://take.quiz-maker.com/results5787611x372144E0-168#tab-1), was von den folgenden bevorzugt implementiert werden soll. 

* ### _derStandard-Artikel - Be Smart Read Smart (BERE)_

  SMART¹-Artikel jederzeit lesen. (Den Text jener, ohne viel "Noise" drumherum und ohne Forum, aber doch.)
  
  ¹ Sehr Mühsam Alle Redaktions-Trolle

* ### _derStandard-Forum - Postings sortieren (POSO)_

  Sortiere alle Postings im Forum nach: _Neueste_ / _Älteste_ oder _Plus_ / _Minus_.

  | Das Sortieren nach _Plus_ / _Minus_ wurde schon von jemand anderem implementiert. Zu finden im [Fork hier bei uns](https://github.com/derstandard-forum/der-standard-forum-popularity-sorter) oder bei der [Originalquelle](https://raw.githubusercontent.com/dasuppan/der-standard-forum-popularity-sorter/refs/heads/main/der-standard-forum-popularity-sorter.js). |
  | :- |

* ### _derStandard-Forum - Bewertungslisten anzeigen (BELI)_

  Zeige zu jedem Posting eine Liste an, wer dieses und wie bewertet hat.

* _derStandard-Profil - Text in eigenen Postings suchen (POSU)_

  Suche in allen Deinen Beträgen nach einzelnen oder zusammenhängenden Wörtern.

## Was brauche ich für so ein Script?

  1. Ein Gerät, auf dem ein Browser läuft. (Nona. :)

     Getestet wurden alle Scripte mit der jeweils letzten Version von:

     1. [Firefox](https://support.mozilla.org/de/products/firefox/installation-and-updates)
     2. [Chrome](https://www.google.com/intl/de/chrome/)

  2. Einen Userscript-Manager als Extension für den jeweiligen Browser, bevorzugt [Tampermonkey](https://www.tampermonkey.net/#download) – mit diesem wurden alle Scripte getestet.

## Wie komme ich zu einem Script?

* Automatisch

  Einfach auf den Link zu einer Datei mit der Endung `user.js` klicken. Dann sollte der Userscript-Manager mit der Installation starten.

* Manuell

  0. Nur im Chrome: In der Toolbar das Puzzleteil (<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/81/Wiki_puzzle_piece_blank.svg/250px-Wiki_puzzle_piece_blank.svg.png" alt="Bild: Puzzleteil" height="16" />) klicken und Tampermonkey anpinnen.

  1. Tampermonkey-Symbol (<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c0/Tampermonkey_logo.svg/250px-Tampermonkey_logo.svg.png" alt="Bild: Tampermonkey-Logo" style="::after{ background-color:white; }" height="16" />) in der Toolbar klicken ➜

     ➜ Dashboard ➜ Utilities ➜ **Import from URL** ➜ _Adresse des gewünschten Scripts von oben eintragen_ ➜ Install ➜ _Userscript Installation_: Install
  2. Tampermonkey-Tab schließen ➜  Fertig.

## Was mache ich nun mit diesem Script?

Grundsätzlich gar nichts. Das läuft jedes Mal im Hintergrund, wenn Du eine Artikel-Seite des STANDARD aufrufst oder mit ⭮ oder F5 aktualisierst. Über das Tampermonkey-Symbol in der Toolbar kannst Du Scripte mit einem Klick auf den Namen de- oder aktivieren.

Dauert die Ausführung eines Scripts zu lange, weil das Forums sehr viele Kommentare enthält, kannst Du es beenden mit:

* Klick auf 🗙 in der Toolbar, dort wo sich sonst Aktualisieren (⭮) befindet (meist unmittelbar links des Adressfeldes).
* Schließen des Browser-Tabs.


***

Wünsche, Anregungen, Beschwerden etc. kannst Du [unter _Issues_ hinterlegen](https://github.com/derstandard-forum/userscripts/issues). Vertrauliche Nachrichten unter [Report a vulnerability](https://github.com/derstandard-forum/userscripts/security).

Möchtest Du Dich erkenntlich zeigen?

<a href="https://www.buymeacoffee.com/Dark_Matters" ><img src="https://img.buymeacoffee.com/button-api/?text=Ja, ich möchte Danke sagen&emoji=❤️&slug=Dark_Matters&button_colour=5F7FFF&font_colour=ffffff&font_family=Poppins&outline_colour=000000&coffee_colour=FFDD00" alt="Ja, ich möchte Danke sagen"/></a>

