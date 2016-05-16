# Jigsaw Puzzle Resolver

## Goal
The goal of the Jigsaw Puzzle Resolver is a robot that will put together a rectangular physical jigsaw puzzle of any size and any amount of pieces.

## Resources

## Requirements
1. The project must sort the pieces of the puzzle to where they should be in the final product.
2. The project must take a puzzle of any size.
3. The project must be able to sort any number of puzzle pieces.
4. The project must be able to get the puzzle pieces out of the puzzle box.
5. The project must be able to put together the puzzle.

## Key Challenges
1. Getting the image recognition to determine the size and shape of the piece
2. Getting the colors or textures on a piece
3. Creating a arm that can pick up puzzle pieces of any size
4. Determining which side of the puzzle piece is the bottom
5. Determining if a puzzle piece got flipped over after the initial picture of the puzzle piece was taken

## Design
### Software
The diagram is in the "Design" directory in the repository.

### Hardware


## Implementation
### Software
The most challenging part of this project is going to be the image recognition for the puzzle pieces.

### Hardware

## Tests
### Software
| Name                | Description                                                   | Done |
| ------------------- | ------------------------------------------------------------- | ---- |
| AddPictureTest      | Test whether the addition of a picture was handled correctly  |      |
| RemovePictureTest   | Test whether the removal of a picture was handled correctly   |      |
| GetPictureShapeTest | Test whether the shape of the puzzle piece can be determined  |      |
| GetPictureColorTest | Test whether the colors of the puzzle piece can be determined |      |

### Hardware
| Name            | Description                    | Done |
| --------------- | ------------------------------ | ---- |
| TakePicutreTest | Take a picture with the camera |      |

## Schedule
| Task                                                  | Projected Completion Date  | Actual Completion Date |
| ----------------------------------------------------- | -------------------------- | ---------------------- |
| Design                                                | 05/27/16                   |                        |
| Detect edges of puzzle piece                          | 06/10/16                   |                        |
| Detect colors on puzzle piece                         | 06/24/16                   |                        |
| Sort puzzle pieces                                    | 07/01/16                   |                        |
| Add hardware to take pictures of puzzle pieces        | 07/08/16                   |                        |
| Add hardware to get the pieces out of the puzzle box  | 07/15/16                   |                        |
| Add hardware to put together the pieces of the puzzle | 07/22/16                   |                        |