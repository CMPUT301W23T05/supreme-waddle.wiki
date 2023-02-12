# QR Hunter

![](https://drive.google.com/file/d/1pn2MEdkqn5Mg7ALRwqPi9FuGlBdU3ok8/view?usp=sharing)

[CRC Card ver6](https://drive.google.com/file/d/1pn2MEdkqn5Mg7ALRwqPi9FuGlBdU3ok8/view?usp=sharing)

[CRC Card ver5](https://drive.google.com/file/d/1jHYkK4uBD-V1cBbS62dPf8OWc_wNuakY/view?usp=sharing)

[CRC Card ver2](https://drive.google.com/file/d/1WksBta1elxdS6N-yzldAxZNcEtSML44K/view?usp=share_link)

[CRC Card ver3](https://drive.google.com/file/d/1eY-OHaCCOPWdlAoActu7VIgVGGXdGC3Z/view?usp=sharing)

## Player
### Player Profile 
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Player can choose what info they wanna show| QR collector |
| Show Unique username | Account |
| Display Contact information | Username list |
| Edit palyers'personal info | Passwords list |
| | Total score  |


### Player list
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display a list of players with related username | Player profile |
| View other player’s profile  | Account |
|  | Search |
|  | View |

### Username list
| Responsibilities | Collaborators |
| ------------- | ------------- |
| save all usernames have created by players | Account  |
|   | Privacy |
|  | Player profile  |
|  | System |
|  | Search |
|  | Player list |
|  | Player profile |

## QR
### QR code:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Distinguish other scannable codes| Zebra and google libraries|
|Human readable name|QR collector|
| Record player's usernames have been scanned|username list|
| Can be comment|text|
| Display unique visual code|view|
| Has location information |geolocation|
|Ask players whether they want to save codes|Privacy|
|displayed on map|map|
||Svae|
||player profile|
||phone camera|
||QR collector|

### total score:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Track points collected by QR collector | QR collector|

### QR collector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Scan QR codes | System |
| Record Geolocation(YES/NO)  | Wallet  |
| Count numbers of QR code scanned | Photo camera  |
|  | Privacy |
|  | Geolocation |
|  | Map |
|  | QR code |

### Phone Camera
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Add QR code to wallet | QR code  |
| Scan a photo of the QR code  | Wallet  |
|  | QR collector  |
|  | Photo |

### QR code scorer
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Calculate the score of the QR cdoe | QR collector  |
|   | System  |


## System
### System
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Prompts QR collector for the photo of the object scanned | QR collector |
| Tell the user score of QR code | QR code scorer |
| Add QR score from scorer to total score | total score |
| Records hash of QR code | map |
| Save picture or not | Geolocation  |
| get geolocation info |  |

## Text:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| for comment in QR codes | QR Code|
| for registering players input their info | sign up|

## QR collector:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Scan QR codes| photo camera|
| Record Geolocation(YES/NO)| geolocation|
| Count numbers of QR code scanned|system|
| Add saved codes here|QR code|
| |privacy|
| |map|
| |wallet|
### Sign up:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Be able to let users go back to the login screen and log into their accounts |Login|
| Be able to let new players sign up for their new accounts and add new registered usernames|Username list|
|create a new player profile for a newly registered player |player profile|
|add new registered password |passwords list|
|create a new account for a newly registered player |account|
|Be able to let players log in as guests|Guest|
|Be able to let the user input their information to complete the register|Text|

### Remember me:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Be able to remember players' usernames and passwords, so players don't have to log in with passwords every time | system|
| |account|
| |player profile|
| |passwords list|
| |Username list|

### Save:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| no large QR code save online| QR collector|
| no large Photo saved online| Phone Camera|
| no large avatar from user profile saved online|Photo|
| no large map picture save online|Map|
| check whether the player wants to save the user name for the next login|system|
| |passwords list|
| |Username list|
||Wallet|

### Privacy:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Deicide whether record QR code| QR collector|
| Deicide wether record geolocation| geolocation|
| Deicide what information the player wants to show to other players in profile|Player profile|
| |view|

### Photo:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| display scanned QR code| QR collector|
| Access from camera| Phone Camera|
| |system|

### Username List:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| save all usernames created by players| system|
| |player profile|
| |search|

### Player List:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Display a list of players with related usernames | system|
|View other player’s profiles|View|
| |search|
| |player profile|

### View:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Display basic info owner permitted to show | player profile|
| |search|




