Die Gameengine transzendiert [Back](https://github.com/TrueDoctor/DiscoBot/wiki/Backend) und [Frontend](https://github.com/TrueDoctor/DiscoBot/wiki/Frontend) und bildet die Spielwelt ab. Sie besteht aus Teilen, wie dem Spritesystem, Hitboxen, Gravitation, Animationen, Inputverarbeitung etc.

## Spritesystem
Sprites sind Texturen, welche auf dem Bildschirm angezeigt werden. Die Texturen werden alle in einer großen Bilddatei, dem Texture-Atlas abgespeichert. Dem Frontend werden dann nur die Eckpositionen jedes Sprites übergeben.
## Hitboxen
Alle nicht rein optische Objekte sind von einer Hitbox umgeben. Zum Beipiel besteht der Charackter aus mehreren Hitboxen, welche die Gliedmassen modellieren. Auch Waffen, der Boden und Anfriffe besitzen Hitboxen.
## Gravitation
Alle Objekte des Spiels fallen beschleunigt nach unten, sofern nicht eine andere Kraft dem entgegenwirkt, dies kann Beispielsweise durch ein Stehen auf dem Boden erbracht werden.
## Animationen
Die von Dragonbones generierten json Dateien müssen noch in ein für uns nutzbares Format umgewanfelt werden. Dafür berrechen wir für jeden Animationsframe die relativen Positionen aller Knochen und speichern diese als Binärdatei.
## Inputverarbeitung
Den Input bekommen wir von dem Webgl canvas.