If using the `serial` communication interface, you'll need to send messages to your device in the following format:

`<StartByte>,<StripNumber>,<StringLength>,<String>,(OPTIONAL <ArgNumber>,<Arg1>,<Arg2>,...),<EndByte>`.

- `StartByte`: The byte needed to begin reading a valid message, `254`.
- `StripNumber`: The index of the virtual LED strip to edit.
- `StringLength`: The number of characters in the `String`.
- `String`: The name of the effect to set.
- `ArgNumber`: **OPTIONAL** number of optional arguments sent to the effect e.g. R, G, B values for setting a solid colour.
- `Arg`, `Arg2`, `...` : **OPTIONAL** The individual arguments sent to the effect e.g. R, G, B values for setting a solid colour.
- `EndByte`: The byte needed to finish reading a valid message, `255`. If missing, reading will be stopped and the LED effects will not be updated.

### Example Without Args

`254,0,11,rainbowwave,255`

### Example With Args

`254,0,10,solidcolor,3,40,50,60,255`