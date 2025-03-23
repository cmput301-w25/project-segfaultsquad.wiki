Ayaan: completed follow requests. But follows are settling only into firebase under users data. Not under the following document. Fix that for retrieval. Make the following data also save to the follows database document

Testing if offline works:
- Working upon confirm, says log cat saving mood, but doesn't save in firebase - Good
- Hitting confirm isn't going back to map fragment - Bad (Very bad) - pauses app to reload upon getting internet connection
- Saves after reconnecting to wifi and shows toast right after creating - Needs fixing

To-do:
 - Ayaan: ability to follow other people (searchprofilefragment - (un)follow button - pfp for other users)
 - Suryansh: Comment stuff - 5.07
 - Manraj: push geolocation stuff - will be tested out soon

Bugs and Issues
- Following Screen 
  1. change icon following follow requests
  2. should show 3 most recent moods of followed ppl only, currently shows something else
  3. should show correct usernames - currently shows current users username
  4. filter dropdown location is incorrect
  5. filter not working
- Comments
- Pls implement the damn maps













