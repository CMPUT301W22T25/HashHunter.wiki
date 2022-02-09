# Class: Account
Collaborator: Score, Leaderboard, Player <br />
Responsibilities: Keeps track of player, Keeps track of a users score, Able to display stats to leaderboard <br />

# Class: Scanner
Collaborator: QR Code, Account<br />
Responsibilities: Scan QR Codes<br />

# Class: Location
Collaborator: Map, QR Code<br />
Responsibilities: Has a geolocation, Able to display location to the map<br />

# Class: Admin
Collaborator: QR Code, Player, Account<br />
Responsibilities: Delete QR codes, Delete Players<br />

# Class: Comments
Collaborator: QR Code, Player<br />
Responsibilities: Attach a text message to a QR code<br />