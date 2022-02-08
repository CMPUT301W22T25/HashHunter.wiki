# Class: Player
Collaborator: Account, QR code<br />
Responsibilities: Represent user, Has an account, has collection of QR codes<br />

# Class: QR code
Collaborator: Comment, Photo, Location, Scanner<br />
Responsibilities: Represents QR code, has comments, has photo, has location, put into game through scanner<br />

# Class: Map
Collaborator: Location<br />
Responsibilities: Represent map, has locations had by QR codes<br />

# Class: Leaderboard
Collaborator: Account<br />
Responsibility: Represent leaderboard, has collection of accounts sorted by ranking<br />

# Class: Photo
Collaborator: QR code<br />
Responsibility: Represent photo had by a QR code<br />
