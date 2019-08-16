## Couleurs
| channel | params | output |
| ------------- | ------------- | ------------- |
| db_getColors | | `string[]` |

## Dactylo
| channel | params | output |
| ------------- | ------------- | ------------- |
| db_getAssocList | `{input: "string", output: "string"}[]` | {input: string, output: string}[] |
| db_removeAssoc | `{input: "string", output: "string"}[]` | {input: string, output: string}[] |
| db_addAssoc | `{input: "string", output: "string"}[]` | {input: string, output: string}[] |

 ## Notes
| channel | params | output |
| ------------- | ------------- | ------------- |
| db_notes_getNoteList | | NoteMetaData[] |
| db_notes_getNote | `id: string` | Note |
| db_notes_saveNewNote | `title: string, content: string, options: {matiere?: string, isfavorite?: boolean, filename?: string}` | Note |
| db_notes_saveNote | `note: Note` | Note|
| db_notes_setProperty | `property: string, value: (string\|number\|boolean), id: string` | NoteMetaData |
| db_notes_deleteNote | `id: string` | NoteMetaData[]

## Matières
| channel | params | output |
| ------------- | ------------- | ------------- |
| db_matieres_getMatieres | | Matiere[] |
| db_matieres_addMat | `name: string, colorcode: string` | Matiere[] |
| db_matieres_removeMat | `id: string` | Matiere[] |
| db_matieres_setProperty | `property: string, value: (string\|number\|boolean), id: string` | Matiere |

## Autres
| channel | params | output |
| ------------- | ------------- | ------------- |
| openSettings | `key: string` | void |
| amIMaximized | | boolean|
