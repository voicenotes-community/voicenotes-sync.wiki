Available as a command: `voicenotes-sync:delete-remote-voicenote` from within a VoiceNotes note.

You can use this with the [meta-bind plugin](https://www.moritzjung.dev/obsidian-meta-bind-plugin-docs/) and add a button to your template like so:


````
```meta-bind
style: primary
label: Delete Online Note
action:
  type: command
  command: voicenotes-sync:delete-remote-voicenote
````

Ends up working out nicely in my personal workflow. Hope that helps!
