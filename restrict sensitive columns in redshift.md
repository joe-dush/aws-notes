[[_use_case]] [[redshift]]

- create groups for users (e.g. finance, analyst)
- use [[column level access control]] grant permissions on all or only specific columns
	- `GRANT <action> (<col1>, <col2>) ON <table> TO GROUP <group>;`

This is recomended over using a view selecting restricted columns now for some reason