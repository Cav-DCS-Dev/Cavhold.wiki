Short user guide for any new admins. What commands to use, how to register as admin etc. No sensitive information on here.


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>



Chat Command | Description
-- | --
-admin id spec | List IDs of   players to kick to spectator
-admin   id spec _X_ | Kick   player to spectator
-admin id kick | List IDs of   players to kick
-admin id kick _X_ <br />-admin kick _player_ | Kick   player
-admin id ban | List IDs of   players to ban
-admin   id ban _X_ <br />-admin   ban _player_ | Ban   player
-stats show |  Show all connected player stats.
-full stats id _X_ |  See detailed stats of a connected player.
-admin score | Displays the   current penalty status of all connected players.
-admin score   statID _X_ | Displays a   detailed breakdown of a specific players penalties. Uses the   "statId" associated with each player as found in the stats file.
-admin forgive _id type index_ | Forgives a player   of a specific penalty.      id : statId     type : th, tk, ch, ck represent teamHit, teamKill, collisionHit, and   collisionKill.      index : The index of the penalty as described in score statId or the   penaltyStats.lua file.
-admin add   _player_ | Add player as an   admin.



</div>

<!--EndFragment-->
</body>

</html>
