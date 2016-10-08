# routes
- **"/"** --> Anzeigen von Einträgen
- **"/create"** --> show create page (?style=black)
- **"/edit"** --> show edit page (?id=[#] & style=black)
- **"/save"** --> save the note (style=black)
POST method
requestBody: title=tileValue&desc=descValue

# controller

- check query parameters
- if all query params good --> get data from **noteService**
- render data with template

##noteController
- showNotes
- showCreateNoteView
- showEditNoteView
- saveNote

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

- index.hbs template (show all notes)
- noteEntry.hbs
- updateNoteDetail.hbs