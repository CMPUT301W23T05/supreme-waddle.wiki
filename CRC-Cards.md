# QR Hunter

![](https://drive.google.com/file/d/1pn2MEdkqn5Mg7ALRwqPi9FuGlBdU3ok8/view?usp=sharing)

[CRC Card ver6](https://drive.google.com/file/d/1pn2MEdkqn5Mg7ALRwqPi9FuGlBdU3ok8/view?usp=sharing)

[CRC Card ver5](https://drive.google.com/file/d/1jHYkK4uBD-V1cBbS62dPf8OWc_wNuakY/view?usp=sharing)

[CRC Card ver2](https://drive.google.com/file/d/1WksBta1elxdS6N-yzldAxZNcEtSML44K/view?usp=share_link)

[CRC Card ver3](https://drive.google.com/file/d/1eY-OHaCCOPWdlAoActu7VIgVGGXdGC3Z/view?usp=sharing)

#latest version
## Player
### Account:
| Responsibilities | Collaborators |
| ------------- | ------------- |
| show QR codes in wallet| QR collector |
| press the QR code to view the details  | QR code|
| press the scan code button to switch to the camera| Username list |
| press the map button to switch to map|  |

### Wallet:
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Contain QR codes| QR code |

### Player Profile 
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Players can choose what info they want to show| QR collector |
| Display Unique username | Account |
| Display Contact information | Username list |
| Edit players' personal info by using the Edit button|  |
|display the home button, which lets players back to the wallet| Total score  |

### Username List:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| save all usernames created by players| system|
| there should not be any repeated usernames|player profile|
| |search|

### Password List:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| save all passwords created by players| system|
| there should not be any repeated passwords |player profile|
|cannot be accessed by other players |privacy|


## QR
### QR code:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Distinguish other scannable codes|QR collector|
|unique and human-readable name|text|
| Record player's usernames have been scanned|username list|
|View the image by pressing the view image button|view|
| Has location information |geolocation|
|Ask players whether they want to save codes||
|displayed on nearby areas on the map||
|Can be comment||
|View the comments by pressing the view text button||
|Can be deleted by pressing the delete button||



### total score:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Track points collected by QR collector | QR collector|

### QR code score:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| keep track of points earned from QR code | QR collector|

### QR collector
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Scan QR codes | System |
| Record Geolocation(YES/NO)  | Privacy |
| Count numbers of QR code scanned | QR code  |
| show nearby codes on map | Map |
|  | Geolocation |

## System
### System
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Prompts QR collector for the photo of the object scanned | system |
| Tell the user score of the QR code |QR code|
| Add QR score from scorer to total score | total score |
| Records hash of QR code | QR collector|
| get geolocation info | Geolocation|

### Photo:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| display scanned QR code| QR collector|
| Access from camera| Phone Camera|
| |system|

### Phone Camera
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Add QR code to wallet | wallet |
| Scan a photo of the QR code  | phone camera|
| Save picture or not |privacy |
|  | QR collector  |
|  | QR code|

### Text:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| for comment in QR codes | QR Code|
| for registering players, input their info | sign up|

### Map:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Show nearby codes and their scores | QR Code|
|display the home button, which lets players go back to their wallet|account|

### Geolocation:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| track/save the location of the photo scanned  | QR Code|


### Album:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Provide pictures for avatar | photo|
|  |phone camera|
|  |system|
|  |player profile|

### Sign up:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Be able to let users go back to the login screen and log into their accounts |Login|
|create a new player profile for a newly registered player |player profile|
|create a new account for a newly registered player |account|
|Be able to let players log in as guests|Guest|
|Be able to let the user input their information to complete the register|Text|

### Login:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Login button Be able to let users log into their accounts by inputting usernames and passwords|account|
|Remember check box can remember players' usernames and passwords, so players don't have to log in with passwords every time |player profile|
|sign up button can let new players sign up for their new accounts|sign up|
|guest button be able to let players log in as guests|Guest|
||Text|

### Remember me:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Be able to remember players' usernames and passwords, so players don't have to log in with passwords every time | system|
| skip login and get into account directly|account|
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
| check whether the Player wants to save the username and passwords for the next login|system|

### Privacy:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| ask players whether they want to record QR code| QR collector|
| ask players whether they want to record geolocation| geolocation|
| ask players what information they want to show to other players in their profile|Player profile|
| |view|

### Search:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Display a list of players with searched username |ranking|
|Press username in the list to view other Player’s profiles|View|
| |player profile|

### Ranking:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Display a list of players with searched username |search|
|Press username in the list to view other Player’s profiles|View|
|display a list of player usernames by their rank numbers |player profile|
| ||

### player profile View:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Display basic info owner permitted to show | player profile|
| |search|




