Welcome to the trainTracksSolver wiki!

# Solving Techniques
## Join (J)
For any given piece of track, the square adjacent to an open end of it must contain a piece of track.
## Row/Column Full (F)
If the number of required squares in a row or column are either full or must be filled, the other squares in the column must be empty.
## Row/Column Full (E)
If the number of required squares in a row or column is equal the the number of non-empty squares, the other squares in the column must be filled.
## Only Possibility (O)
If the square must be filled, and there is only one valid track element to fill it, it must be filled with that piece of track.
### No collisions speciality (OC)
Sometimes, a square may have more than one valid track element that could theoretically fill it. However, all but one of those would result in an incompletable track. Therefore, it must be filled with the only option
