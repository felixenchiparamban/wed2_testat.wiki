# Model

**Note object**
* _id [auto generated]
* Title (required)
* Description 
* priority [1-5] (required, zahl)
* dueDate[Date]
* isFinished [boolean]
* createdDate [date]
* modifiedDate [date]

# Functions

## Anzeigen von Einträgen
### buttons
1. create new note
2. sort buttons(by finish date, by created date, by importance)
3. style switcher
4. show/hide finished notes
5. edit buttons for each note

### list of notes
note view
- first column ( due time, check box for isFinished)
- second column ( note title and priority, description)
- third column (edit button)
- if there are no notes, show a message 
"**Keine Todo gefunden**"

## Sortieren von Notizen
- ?sortBy=[finishedDate/createdDate/priority]&sortOrder=[asc/desc]
- default: sorted by due date in asc order

## Show/Hide finished notes
- ?showFinished=[false/true]
- default true

## Switch style
- ?style=[black/white]
- default white

## Fluides Design
- css @media-queries (width)



