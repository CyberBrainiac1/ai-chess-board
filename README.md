# AI Chess Board

![AI chess board CAD render](assets/onshape-final-board.png)

This is a CAD prototype for an AI chess board that can play against a person or run a game by itself. The main idea is to keep the top of the board clean while a hidden gantry moves an electromagnet under the board to pull magnetic pieces from square to square.

Right now the project is focused on the mechanical design: the board, the piece layout, the motor space around the edges, and the first gantry movement system.

## Design

- 8x8 chess board with coordinate labels built into the top.
- Extra space around the board for motors, pulleys, and other hardware.
- A hidden under-board gantry so the movement system stays out of the way.
- An X-axis belt drive using a pancake stepper motor for smoother movement.
- A carriage design for mounting the electromagnet under the board.

## Files

- `Final-one part.step` - the full CAD export in one STEP file.
- `Final-seperated parts.zip` - separated part files for easier printing or editing.

## CAD links

- [Onshape model](https://cad.onshape.com/documents/1cbaea3dad198c57503c0de3/w/80102bb0b785b08f028563c8/e/d7915a48a96680a1de478e0c)
- [Stardance devlog](https://stardance.hackclub.com/projects/17094)

## Progress

### Board base

The first version started with the main board, the chess grid, and mounting space around the edges.

![Chess board base CAD](assets/chessboard-base.webp)

### Under-board movement

The movement system is planned around a gantry under the board, with an electromagnet used to move the pieces from below.

![Under-board gantry CAD](assets/under-board-gantry.webp)

![Underside view with gantry](assets/onshape-under-board.jpg)

### X-axis belt drive

The current X-axis design uses a belt drive and pancake stepper motor. This should make the carriage movement smoother and more accurate while keeping the whole system compact.

![X-axis belt drive CAD](assets/x-axis-belt-drive.webp)

### Current Onshape view

![Onshape final assembly view](assets/onshape-browser-view.png)

## Next steps

- Test the gantry movement across the board.
- Make sure the electromagnet lines up with each square.
- Keep shrinking the mechanism so the board does not get too thick.
- Start connecting the CAD design to the electronics and control software.
