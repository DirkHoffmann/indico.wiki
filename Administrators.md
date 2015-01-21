# Administration Tools

## Tips and Tricks

### How to retreive a deleted meeting?

_Valid for (at least):_ Version 1.0.

Indico currently stores deleted content in a "Trash Can". There is a "meeting restore" script available in `bin/recovery`:

[[https://github.com/indico/indico/blob/master/bin/recovery/restore_meeting.py]]

or [[https://github.com/indico/indico/blob/v1.0/bin/recovery/restore_meeting.py]] specifically for v1.0.

The only thing you need to give it is the meeting ID and the destination category. It may take a while depending on how many deleted meetings there are in your system.

_See also:_ [[project-indico-administrators|https://groups.cern.ch/group%2Fproject-indico-administrators%2FLists%2FArchive%2Fhow to recover deleted conference]]