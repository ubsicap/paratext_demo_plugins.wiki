The Plugin API provides a write lock to coordinate changes being made by the plugin with changes made by Paratext.
The typical sequence is:
1. Plugin gets the write lock for the passage it intends to modify
1. Plugin gets the scripture passage from Paratext
1. Plugin modifies the scripture passage
1. Plugin writes the scripture passage to Paratext
1. Plugin releases the write lock

