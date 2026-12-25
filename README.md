# ChessViz openings

The online library of ChessViz, a free and open-source chess opening trainer. The app reads this library, so new openings reach players without an update of the app.

- `openings/ID.pgn`: one opening each. Every line has a name, notes for the moves and a closing comment.
- `evaluations/ID.txt`: the evaluation of every position in it, made with Stockfish.
- `index.json`: the catalogue the app reads. It is generated; do not edit it by hand.

The PGN files open in any chess program.

## License

GPL-3.0-or-later, like the app. See [LICENSE](LICENSE).
