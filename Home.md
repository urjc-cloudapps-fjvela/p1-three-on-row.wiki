Welcome to the p1-three-on-row wiki!

https://plantuml-editor.kkeisuke.com/

![](https://plantuml-server.kkeisuke.app/svg/NL5D2y8m3BtdL-GuPVCd354yAoBiC7OeDcYnjj9MvX3_k_tQ_3WrUIylBqcNrZ7ZxbS904V9hCN3sH1jrLxtJq2yIJOKCtXbSkTJCXYOjPRQ-7UdhN12ApJ4k2_D39x8nI2gitobcU4VTTkrdOzx8nn5fR2DK8fC4Uc0M7AZGUesPYLEDM76ZUB4lwsciOBRenm2G-f-pTC5j3bxtn9NaXqlFlK5dzrnNbLrclSVJJU0jCjYKKzMaA_pWurWx9TkbfHV0C2I5FUVy0O0.svg)

```
@startuml


class ThreeOnRow{
  play()
}
class Player {
  Color
  Position read()
  Color getColor()
}

class Board {
  Color[][]
  write()
  isWinner(Color)
  setPositionColor(Position, Color)
  playEnded()
}

class Position {
  x,y
}

enum Color {
  White, Black
  }

ThreeOnRow *--> Board
ThreeOnRow *-->Player
Board ..> Position
Player ..> Position

Player *--> Color
Board *--> Color


@enduml