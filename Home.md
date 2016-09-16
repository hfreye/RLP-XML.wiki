# RLP als Open Data #
Der RLP soll in maschinenlesbarer Form veröffentlicht werden. Damit werden folgende Vorteile erwartet
* der RLP kann als Metadatum für OER und Mediendistribution des Landes genutzt werden
* externe Medienprogduzenten können "sicher" den RLP referenzieren (z.B. Standards adressieren)
* Softwareproduzenten müssen nicht fehlerträchtig digitalisieren
* Verweise auf Pläne lassen sich in Zukunft zumindest halbautomatisch übersetzen (zwischen einzelnen Bundesländern und bei RLP-Neuauflagen)

# Format #
Der maschinenlesbare Plan soll als XML-Datei veröffentlicht werden, dessen Struktur in einer Schema-Datei beschrieben wird.

## Das [[RLP-Schema|Schema]] ##
Damit die maschinenlesbare Form des RLP möglichst gut nachnutzbar ist, soll das Gesamtwerk als XML veröffentlicht werden. Um die Struktur darzustellen bieten wir ein "Schema" dafür an. Dieses [[RLP-Schema|Schema]] legt die Struktur des Plans fest. Damit ist es dann auch möglich einzelne Teile zu definieren (z.B. Fachplan Mathematik, Fachplan Polnisch, Basiscurriculum Sprachbildung, ...). <br />
Damit wäre auch eine maschinenlesbare Auszeichnung des "normalen" Onlineplans möglich. Das ist aber z.Z. nicht geplant. Da der RLP-Online aber weiterentwickelt wird ist es aber u.U. in der Zukunft denkbar die "menschenlesbare" (http://bildungsserver.berlin-brandenburg.de/rlp-online/) und die "maschinenlesbare" (demnächst http://bsbb.eu/rlp110.xml) Form zusammenzuführen.

## Die Codierung ##
Um einzelne Teile eindeutig referenzieren zu können werden alle Teile (Kompetenzen, Standards, Inhalte, ...) mit einem Identifier (id im [[RLP-Schema|Schema]]) versehen.

Der Namensraum für den Plan ist bbb-rlp110- \(???)darin wird dann 
* im Textteil analog zur normalen Numerierung 
* die Kompetenzen nach Kompetenzmodell
* die Inhalte nach fachspezifischen Gesichtspunkten
gegliedert und codiert.

