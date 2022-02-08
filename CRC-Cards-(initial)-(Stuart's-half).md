# Class: Player
Collaborator: Account, QR code<br />
Responsibilities: Represent user, Has an account, has collection of QR codes<br />

# Class: QR code
Collaborator: Comment, photo, location<br />
Responsibilities: Represents QR code, has comments, has photo, has location<br />

# Class: Map
Collaborator: location<br />
Responsibilities: Represent map, has locations had by QR codes<br />

# Class: Leaderboard
Collaborator: Account<br />
Responsibility: Represent leaderboard, has collection of accounts sorted by ranking<br />

# Class: Photo
Collaborator: QR code<br />
Responsibility: Represent photo had by a QR code<br />
