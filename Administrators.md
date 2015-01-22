# Administration Tools

## Tips and Tricks

### How to retrieve a deleted meeting?

*Valid for: < 2.0*

Indico currently stores deleted content in a "Trash Can". There is a "meeting restore" script [available in `bin/recovery`](https://github.com/indico/indico/blob/master/bin/recovery/restore_meeting.py).
The only thing you need to give it is the meeting ID and the destination category. It may take a while depending on how many deleted meetings there are in your system.

See also this [related thread in the mailing list](https://groups.cern.ch/group%2Fproject-indico-administrators%2FLists%2FArchive%2Fhow to recover deleted conference)