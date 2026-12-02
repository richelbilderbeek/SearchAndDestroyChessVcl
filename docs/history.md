# History

SearchAndDestroyChess (VCL) is a variant on chess, also called
[Kriegspiel](http://en.wikipedia.org/wiki/Kriegspiel_(chess))
or [Dark Chess](http://en.wikipedia.org/wiki/Dark_chess).
In SearchAndDestroyChess you can only view that part of the board
that is 'seen' by your pieces.

The following special rules apply to SearchAndDestroyChess:

- a player cannot be in chess, nor in checkmate.
  Instead, if the king is captured, the capturer wins.
  This is because it is possible for a king to be in check without knowing it
- Normal rules to en passant capture apply.
  But when a pawn can be captured en passant, this pawn is visible.
  This makes a pawn look sideways for only one turn.
  This is because the attacker must be able to see that he/she can make an en passant capture
- Normal rules to castling apply, except that castling can take place
  when in chess and through attacked squares.
  This is because it is possible for a king to be or getting in check without knowing it
- a pawn always gets promoted to a queen

SearchAndDestroyChess (VCL) is programmed in [C++](https://github.com/richelbilderbeek/Cpp)
using the IDE [C++ Builder](https://github.com/richelbilderbeek/cpp/blob/master/content/CppBuilder.md) 6.0.
It uses the [STL](https://github.com/richelbilderbeek/cpp/blob/master/content/CppStl.md), VCL and [Boost](https://github.com/richelbilderbeek/cpp/blob/master/content/CppBoost.md) libraries.

One month after putting SearchAndDestroyChess online,
I found out I wasn't the first to have invented this variant :-(.
