# Player
	- Collaborator: PlayerList, GameCode, ProfileActivity, ScanSubmitActivity
	- Responsibilities
		- Keep collections of Codes of user
		- Keep information about a user
		- Store login QR code to connect to Player
		- Store status QR code to show player profile
# Owner
	- Collaborator: PlayerList, GameCode, ProfileActivity, ScanSubmitActivity
	- Responsibilities
		- Is a player
		- Delete QR codes, players
# PlayerList
	- Collaborator: Player, SearchActivity, ExploreActivity
	- Responsibilities
		- Keep a list of players
		- Sort list of players
		- Filter list of players
# GameCode (Model for QR code)
	- Collaborator: Player, Photo, Location, ScanSubmitActivity, MapActivity, ProfileActivity, CodeActivity
	- Responsibilities
		- Keep tracks information about a QR code
		- Calculate points of a QR code (possibly static)
		- Store comments for a QR code
# PlayerCode (Controller for player)
	- Collaborator: Player, LoginActivity, RegisterActivity, Scanner
	- Responsibilities
		- Let player access their account
		- Generate status QR code to link to player profile
# Comment
	- Collaborator: Player, GameCode, CodeActivity
	- Responsibilities
		- Represents a comment made by a player
# Photo
	- Collaborator: GameCode, CodeActivity
	- Responsibilities
		- Represent an image associated with a QR code
# Location
	- Collaborator: GameCode, MapActivity, CodeActivity
	- Responsibilities
		- Represent a geolocation in the real world
# Scanner
	- Collaborator: ScanActivity
	- Responsibilities
		- Read QR code and determine type of qr code
		- Compute score if QR code not for login/status
		- Send results/score to ScanActivity, LoginActivity, or ProfileActivity depending
# LoginActivity
	- Collaborator: PlayerCode, Player, Scanner
	- Responsibilities
		- Log a player into the app
# RegisterAvtivity
	- Collaborator: PlayerCode, Player
	- Responsibilities
		- Generate a unique code for a player, save to device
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
	- Collaborator: ScanSubmitActivity, GameCode, Scanner
	- Responsibilities
		- Connect camera/gallery and send information to Scanner
		- Display calculated points
		- Send Code information to ScanSubmitActivity 
# ScanSubmitActivity
	- Collaborator: ScanActivity, GameCode, Player, ProfileActivity
	- Responsibilities
		- Prompt users for more information about the code if applicable
		- Create GameCode object if unique and assign to the player
		- Show profile if status QR code
# MapActivity
	- Collaborator: GameCode
	- Responsibilities
		- Display GameCode in a certain area
		- Search a location
		- Link to corresponding CodeActivity page
# ProfileActivity (View for player)
	- Collaborator: Player, GameCode, Scanner, Owner
	- Responsibilities
		- Display information about player
		- Link to corresponding CodeActivity page
		- Generate status QR code to link to profile
		- Option to delete player if owner
# CodeActivity (controller/view for GameCode)
	- Collaborator: GameCode, Photo, Location
	- Responsibilities
		- Display information about GameCode
		- Add comment to a GameCode
		- Option to delete GameCode if owner