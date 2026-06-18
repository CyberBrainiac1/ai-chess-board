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

## Automated Chessboard BOM

| # | Part | Qty | Selected spec / option | Purpose | Est. unit price | Est. total | Notes |
| - | ---- | --- | ---------------------- | ------- | --------------- | ---------- | ----- |
| 1 | Round magnets | 1 pack | 50pcs, 15mm x 1.5mm round magnets | Magnets for the chess pieces | $0.99 | $0.99 | Used inside the pieces so the electromagnet can pull them |
| 2 | Round electromagnet | 1 | P15/H15mm, 12V suction electromagnet | Moves the chess pieces from under the board | $3.83 | $3.83 | Small enough to mount on the moving carriage |
| 3 | NEMA 17 stepper motor | 2 | 42x42x38mm, 1.5A, 42Ncm, 1.8° | Main motion motors | $10.99 | $21.98 | Using 2 of the bigger NEMA 17 motors |
| 4 | Pancake NEMA 17 stepper motor | 1 | 42x23mm, 1A, 17Ncm, 1.8° | Compact belt-driven axis motor | $10.50 | $10.50 | Smaller motor for tight spaces |
| 5 | T8 lead screw kit | 1 set | 2pcs 400mm T8 lead screws with nuts, 8mm lead | Linear motion system | $6.21 | $6.21 | Comes as a 2-pack |
| 6 | A4988 stepper driver modules | 1 pack | 5pcs A4988 drivers with heat sinks | Controls the stepper motors | $10.19 | $10.19 | Enough drivers for multiple axes |
| 7 | Estimated tax | 1 | About 10% of parts subtotal | Sales tax estimate | $5.37 | $5.37 | May change depending on checkout |
| 8 | Estimated shipping / import cost | 1 | Shipping and import padding | Covers shipping or import fees | $10.00 | $10.00 | Added as a safe estimate |
| 9 | Extra buffer | 1 | Just-in-case extra cost | Covers price changes or small missing parts | $10.00 | $10.00 | Added so the budget is not too tight |

**Estimated parts subtotal:** $53.70  
**Estimated total with tax, shipping, and buffer:** **~$80.00**
