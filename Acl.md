## Permissions Table

(work-in-progress)

|           | Admin            | Read               | Write          | Execute (Subscribe)
| --------- | ---------------- | ------------------ | -------------- | --------------------
| Actor     | Manage profile   | See full profile.  | Edit profile   | Follow/become friends (or if friends already, react)
| Object    | Manage reactions | Read               | Edit           | Subscribe/*react*
| Graph     | Moderate/profile | Read contents      | Post content   | Subscribe

React
--
Should be a multiplicable edge, with content.
From Actor to Content
much like Like. (which is not multiplicable)

Posting content in a graph
--
Anyone who can **enter** this graph should be able to post, if there is such a content type?
join, a new edge?

Private message => write
React => subscribe

