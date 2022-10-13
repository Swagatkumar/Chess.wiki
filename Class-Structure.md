# Interface List
## Piece
- boolean isValidMove(int[] pos1, int[] pos2)
- String[] getValidMoves(String currentPos)
# Class List
## Player
### Static variables
- Player player1 - private
- Player player2 - private
### Instance variables
- String displayName
- Piece[] ownedPieces
- Piece[] capturedPieces
- String role;
### Instance methods
- void movePiece(String pos1, String pos2)
- void printBoard()
### Static methods
- void printPlayer1Board(Piece[][] board) - private
- void printPlayer2Board(Piece[][] board) - private
- void createPlayer1(String name)
- void createPlayer2(String name)
- Player getPlayer1()
- Player getPlayer2()
## Board
### Instance variables
- Piece[][] board
### Instance methods
- Piece[][] getBoard()
- void resetBoard()
### Static methods
- Board getInstance()
- Piece[][] getInitialBoard()