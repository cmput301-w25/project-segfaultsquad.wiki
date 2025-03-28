- To-do:
  - Manraj: minor UI updates
  - Ayaan: Figure out offline stuff
  - Botsian: location/map
  - Suryansh: comments
  - Mengiang: UI test

- TA Notes:
  - Fix UI as much as possible (this lacking hard)
    - Make text more smaller maybe?
    - Background better
    - Zoom in more to map
    - Make in map mood icons bigger
    - Navigation Bar
  - Offline
  - Demo next Thursday!!!!!!
  - Relative quality will be big factor between 4 parts
    - Fix the UI pls
  - Rigorous testing of app (Screen by Screen)
  - Do UMLs
  - Fix Javadocs


- Notes to fix offline
  - When saved calls save mood in addMoodFragment
  - It applies to every fragament, issue true for every fragment in general
  - When you navigate away android destroys its context of fragment, resulting in null pointer exception
  - Whenever using callbacks wired for "later" behaviour (i.e. DB interaction), check whether getContext() is null