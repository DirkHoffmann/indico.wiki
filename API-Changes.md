# API Changes

## Indico v1.9.0

### General
Removed:
* **_fossil**: since Fossil are not used anymore to serialize
* **complete**: for simplicity and performance reasons, you should now compare the number of results with the expected ammount

Added:
* **additionalInfo**: ???

### Reservations
Added:
* **is_cancelled**: indicates if the reservation has been cancelled by the owner
* **is_rejected**: indicates if the reservation has been rejected
* **needs\_general\_assistance**
* **repeat_unit**: indicates the frequency: *0* for single reservation, *1* for daily, *2* for weekly and *3* for monthly.
* **repeat_step**: indicates the interval of the frequency

### Rooms
Changes:
* **building** is now a string instead of an integer