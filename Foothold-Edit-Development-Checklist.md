### **Pre-Merge Checklist**

Following actions should be done before pushing to Git.

* Rename file to Foothold_X.X.X.miz
* Do restart file upload again in Mission editor for Foothold_X.X.X.miz
* Delete required modules fields in "mission" file
* Create a Git tag when tested for major releases
<br /><br />
### Other Notes

For options file:

["labels"] = 0 -> NO LABELS<br />
["labels"] = 1 -> FULL<br />
["labels"] = 2 -> ABBREVIATED<br />
["labels"] = 3 -> SYMBOL ONLY<br />
["labels"] = 4 -> DOT NEUTRAL<br />

Whenever you save the mission editor on your PC, the options.lua from your local machine copies over to the .miz internals.
The server host's options.lua will override your .miz options.