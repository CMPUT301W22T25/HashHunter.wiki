# Player
	- Collaborator: PlayerList, Code, ProfileActivity, ScanSubmitActivity
	- Responsibilities
		- Keep collections of Codes of user
		- Keep information about a user
# PlayerList
	- Collaborator: Player, SearchActivity, ExploreActivity
	- Responsibilities
		- Keep a list of players
		- Sort list of players
		- Filter list of players
# GameCode
	- Collaborator: Player, Photo, Location, ScanSubmitActivity, MapActivity, ProfileActivity, CodeActivity
	- Responsibilities
		- Keep tracks information about a QR code
		- Calculate points of a QR code (possibly static)
# PlayerCode
	- Collaborator: Player, LoginActivity, RegisterActivity
	- Responsibilities
		- Let player access their account
# Photo
	- Collaborator: GameCode, CodeActivity
	- Responsibilities
		- Represent an image associated with a QR code
# Location
	- Collaborator: GameCode, MapActivity, CodeActivity
	- Responsibilities
		- Represent a geolocation in the real world
# LoginActivity
	- Collaborator: PlayerCode, Player
	- Responsibilities
		- Log a player into the app
# RegisterAvtivity
	- Collaborator: PlayerCode, Player
	- Responsibilities
		- Generate a unique code for a player
		- Generate a player object
		- Log a player into the app
# DashboardActivity
	- Collaborator: Player
	- Responsibilities
		- Summarize Player info
		- Navigation to other pages
# ExploreActivity
	- Collaborator: PlayerList
	- Responsibilities
		- Display global leaderboard in different categories
		- Estimate a player's standing globally in different categories
# SearchActivity
	- Collaborator: PlayerList
	- Responsibilities
		- Show search result from ExploreActivity
		- link to each player's ProfileActivity
# ScanActivity
	- Collaborator: ScanSubmitActivity, GameCode
	- Responsibilities
		- Scan QR code
		- Display calculated points
		- Send Code information to ScanSubmitActivity 
# ScanSubmitActivity
	- Collaborator: ScanActivity, GameCode, Player
	- Responsibilities
		- Prompt users for more information about the code
		- Create GameCode object
		- Assigned GameCode to the player 
# MapActivity
	- Collaborator: GameCode
	- Responsibilities
		- Display GameCode in a certain area
		- Search a location
		- Link to corresponding CodeActivity page
# ProfileActivity
	- Collaborator: Player, GameCode
	- Responsibilities
		- Display information about player
		- Link to corresponding CodeActivity page
# CodeActivity
	- Collaborator: GameCode, Photo, Location
	- Responsibilities
		- Display information about GameCode
		- Add comment to a GameCode