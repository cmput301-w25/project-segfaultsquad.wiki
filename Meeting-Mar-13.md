- Maps can be integrated - Need geopoints in firestore mood event object
  - stored as tuple longitude lattitude

- Not using Google Maps API, open source (do we have to add reference)

- Did last week
  - Suryansh/Manraj: Integrated mood details and edit with app
    - Updated UI mocks
  - Suryansh: fixed up mood analytics 2nd graph, and made emojis faster
  - Mengiyng: UI and Unit tests
  - Botsian: Map
  - Ayaan: UI tests 

- To-do
  - Suryansh: Search other users, view another users profile, ability to follow another participants profile, view requests to follow, view 3 latests mood events of followed users, comments and view all comments
  - Botsian: fix map radius (get location of device, create 5m radius based on that)
  - Ayaan: pull out longitude, latitude from firestore to pull points on map, map of most recent mood events
    - do more UI tests
  - Mengiyng: UI and Unit Tests
  - Manraj: pick up left over map stuff

- Unassigned Tasks
  - Update storyboard with login, profile screen, analytics screen, and with all the new changes
  - Create left over UML tables
  - Make new issues for new reqs/update old issues
  - Landing page should be public posts of people you follow

- TA feedback:
  - keep icons on navbar consistent
  - MAYBE: dont display coords in mood details view
  - Optional: make the date dynamically chooseable
  - Optional: make multiple moods selectable in the filter by mood
  - Optional: allow to see mood analytics for all users

- Note: DO NOT OPEN FIREBASE DOCUMENTS WITH IMAGES OR USER PROFILE IMAGES

- Properly merge the code on Sunday meet
- Public private only are for current user, public posts can be shown by whoever
- Show author of comments
- Test for any complex function
