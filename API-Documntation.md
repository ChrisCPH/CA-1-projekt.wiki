<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d78c50b9-7fff-88b5-4d7f-044cfd9b19f0"><div dir="ltr" style="margin-left:0pt;" align="left">

Method | URL | Request Body (JSON) | Response (JSON) | Error (e)
-- | -- | -- | -- | --
GET | /api/users |   | [user, user, ...](1) |  
GET | /api/users/{id}   Id: A user ID |   | user (1) | (e1)
POST | /api/users | user(1) without id |   | (e2)
UPDATE | /api/users/{id} | user(1) without id | user (1) |  

</div></b><!--EndFragment-->
</body>
</html>