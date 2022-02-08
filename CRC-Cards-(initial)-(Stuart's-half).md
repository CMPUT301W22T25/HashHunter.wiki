* Class: Player
Collaborator: Account, QR code
Responsibilities: Represent user, Has an account, has collection of QR codes

* Class: QR code
Collaborator: Comment, photo, location
Responsibilities: represents QR code, has comments, has photo, has location

* Class: Map
Collaborator: location
Responsibilities: Represent map, has locations had by QR codes

* Class: Leaderboard
Collaborator: Account
Responsibility: Represent leaderboard, has collection of accounts sorted by ranking

* Photo:
Collaborator: QR code
Responsibility: represent photo had by a QR code
