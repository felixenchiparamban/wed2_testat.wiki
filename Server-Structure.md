# routes
- **"/"** --> Anzeigen von Einträgen
- **"/create"** --> create a note (?style=black)
- **"/edit"** --> edit a note (?id=[#] & style=black)

# controller

- check query parameters
- if all query params good --> get data from **noteService**
- render data with template

##noteController
- showNotes
- createNote
- editNote

# service

- nedb connection
- db = "data/notes.db"

##noteStore
- addNote
- editNote
- getNote
- getAllNotes

# model

## note "class/function"
see https://github.com/felixenchiparamban/wed2_testat/wiki/Software-Architecture#model

# view

- index.hdb template (show all notes)
- noteEntry.hdb
- updateNoteDetail.hdb