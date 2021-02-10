# Track Memory on RFID

in this Fork, the track memory is not in the EEPROM. The Software usees the RFID Tag to store the latest track for your audio books or albums.

This brings some prosa and cons:
Pro:
- The Memory is infinty: Okay you need RFID Tags but you can create as much RFID Tags as you want.
- More than one Memory per Folder: If you have more than one Person who wants to hear the same audio book, every Person can have his own progress in the book.
- Every TonUINO can read the Memory: As long as you have the same content on more than one TonUINO, every TonUNIO can read the Memory.
Con: 
- It is neccassary that the RFID Tag Lays on the writer to write on the Tag. If there is no Tag on the writer and the TonUINO wants to erite on it, the track will be stored in an varaibel. As long as the playback runs, nothing special happen. But if there is an unwritten track and you pause the current track, the TonUINO warns you that there is an unwritten track and the last card is needed. If you put another card on, the progres is lost.
 
