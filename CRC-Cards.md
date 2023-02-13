# QR Hunter

#latest version
## Player
### Home:
| Responsibilities | Collaborators |
| ------------- | ------------- |
| show QR codes in wallet| QR collector |
| press the QR code to view the details  | QR code|
| press the scan code button to switch to the camera| Username list |
| press the map button to switch to map|  |

### Wallet:
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Count numbers of QR code scanned | QR code  |
| Contain QR codes| QR code |
|display total score|total score|
|dispaly highest and lowest score||

### Player Profile 
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Players can choose what info they want to show| QR collector |
| Display basic info like Unique username and Contact information| Home|
| Edit players' info by using the Edit button|  |
|display the home button, which lets players go back to their wallet|   |

### Username List:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| save all usernames created by players in the database| system|
| there should not be any repeated usernames|player profile|
| |search|

### Password List:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| save all passwords created by players in the database| system|
| there should not be any repeated passwords |player profile|
|cannot be accessed by other players |privacy|


## QR
### QR code:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|unique and human-readable name|text|
|Record player's usernames have been scanned|username list|
|View the image or text by pressing the view image or text button|view|
|Has location information |geolocation|
|Can be deleted by pressing the delete button|comment|

### comment:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Can be commented on by pressing the comment button|QR code|
|press add comment button to confirm adding comments||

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
| Add QR code to wallet | wallet |
| ask to record geolocation | Privacy |
|  | Geolocation |

## System
### System
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Prompts QR collector for the photo of the object scanned | system |
| Tell the user score of the QR code |QR code|
| Records hash of QR code | QR collector|
| get geolocation info | Hash Generator |
|Ask players whether they want to hash it and a picture of the location||

### Hash Generator
| Responsibilities | Collaborators |
| ------------- | ------------- |
| producing the hash of the QR code and giving it to the system | system |
| draws the hash of the QR code |QR code|


### Phone Camera
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Scan a photo of the QR code  | phone camera|
| Get picture location|privacy |
|  | QR collector  |
|  | QR code|

### Text:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| for comment in QR codes | QR Code|
|for registering players, input their info | sign up|
|for searching other players|search|

### Map:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Show nearby codes and their scores | QR Code|
|display the home button, which lets players go back to their wallet|Home|

### Geolocation:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| track/save the location of the photo scanned  | QR Code|


### Sign up:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Be able to let users go back to the login screen and log into their accounts |Login|
|create a new player profile for a newly registered player |player profile|
|create a new account for a newly registered player |account|
|Be able to let players log in as guests|Guest|
|Be able to allow the user to input their information to complete the register|Text|

### Login:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Login button Be able to let users log into their accounts by inputting usernames and passwords|Home|
|Remember check box can remember players' usernames and passwords, so players don't have to log in with passwords every time |player profile|
|sign up button can let new players sign up for their new homes|sign up|
|guest button be able to let players log in as guests|Guest|
||Text|

### Remember me:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Be able to remember players' usernames and passwords, so players don't have to log in with passwords every time | system|
| skip login and get into Home directly|Home|
| |player profile|
| |passwords list|
| |Username list|

### Save:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| no large QR code save online| QR collector|
| no large Photo saved online| Phone Camera|
| no large avatar from user profile saved online|system|
| check whether the Player wants to keep the username and passwords for the next login||

### Privacy:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| ask players whether they want to keep the QR code| QR collector|
| ask players if they wish to record geolocation| geolocation|
| ask players what information they want to show to other players in their profile|Player profile|
|ask if they're going to record a picture of the location|view|


### Search:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Display a list of players with searched username |ranking|
|Press username in the list to view other Player’s profiles|View|
|Display a list of codes with searched code names|player profile|

### Player Ranking:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Display a list of players with searched username |search|
|Press username in the list to view other Player’s profiles|View|
|display a list of player usernames by their rank numbers with total QR code scores|player profile|

### QR code Ranking:
| Responsibilities | Collaborators|
| ------------- | ------------- |
|Display a list of codes with their scores|search|
|Press the QR code in the list to view their details|View|

### player profile View:
| Responsibilities | Collaborators|
| ------------- | ------------- |
| Display basic info owner permitted to show | player profile|
| |search|


#previous version

![](https://drive.google.com/file/d/1pn2MEdkqn5Mg7ALRwqPi9FuGlBdU3ok8/view?usp=sharing)

[CRC Card ver6](https://drive.google.com/file/d/1pn2MEdkqn5Mg7ALRwqPi9FuGlBdU3ok8/view?usp=sharing)

[CRC Card ver5](https://drive.google.com/file/d/1jHYkK4uBD-V1cBbS62dPf8OWc_wNuakY/view?usp=sharing)

[CRC Card ver2](https://drive.google.com/file/d/1WksBta1elxdS6N-yzldAxZNcEtSML44K/view?usp=share_link)

[CRC Card ver3](https://drive.google.com/file/d/1eY-OHaCCOPWdlAoActu7VIgVGGXdGC3Z/view?usp=sharing)

