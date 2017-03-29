Welcome to the LutrisInGameAPI wiki!

# Unlock Achievement

  Unlocks an achievement

* **URL**

  /achievements/unlock

* **Method:**

  `POST`
  
* **Params**
 
  `Token=[string]`

  `achievement_id=[integer]`


# Set Score

  Uploads a score to a leaderboard

* **URL**

  /leaderboards/set

* **Method:**

  `POST`
  
* **Params**
 
   `Token=[string]`

   `leaderboard_id=[integer]`

   `score=[integer]`


# Attach to leaderboard

  Binds an attachment to a leaderboard score

* **URL**

  /leaderboards/attach

* **Method:**

  `POST`
  
* **Params**
 
   `Token=[string]`

   `leaderboard_id=[integer]`

   `attachment=[string]`


# Get Leaderboard

  Returns all the leaderboards scores

* **URL**

  /leaderboards/get

* **Method:**

  `GET`
  
* **Params**
 
   `Token=[string]`

   `leaderboard_id=[integer]`


# Get attachment

  Returns a leaderoard score attachment

* **URL**

  /leaderboards/get_attachment

* **Method:**

  `GET`
  
* **Params**
 
   `Token=[string]`

   `score_id=[integer]`

# Set stat

  Sets a stat value

* **URL**

  /stats/set

* **Method:**

  `Post`
  
* **Params**
 
   `Token=[string]`

   `stat_id=[integer]`

   `value=[string]`

# Get stat

  Returns a stat value

* **URL**

  /stats/get

* **Method:**

  `GET`
  
* **Params**
 
   `Token=[string]`

   `stat_id=[integer]`