# Stats

## Set stat

  Sets a stat value

* **URL**

  /stats/set

* **Method:**

  `Post`
  
* **Params**
 
   `Token=[string]`

   `stat_id=[integer]`

   `value=[string]`

## Get stat

  Returns a stat value

* **URL**

  /stats/get

* **Method:**

  `GET`
  
* **Params**
 
   `Token=[string]`

   `stat_id=[integer]`

   `user_id=[integer]`

* **Response:**

  * **Content:** `{value: 75, stat:{id: 54, type: "INT", name: "best score", increment_only: true, max_change: 0, min_change: 0, max_value: 100, window: 0, default_value: 0, aggregated: 0}}`

# Achievements

## Unlock Achievement

  Unlocks an achievement

* **URL**

  /achievements/unlock

* **Method:**

  `POST`
  
* **Params**
 
  `Token=[string]`

  `achievement_id=[integer]`

## Get Achievements

  Returns all the achievements

* **URL**

  /achievements/get

* **Method:**

  `GET`
  
* **Params**
 
  `Token=[string]`

  `achievement_id=[integer]`

  `user_id=[integer]`

* **Response:**

  * **Content:** `{"achivements":[
                    completed: true, achievement:{id: 101, name: "Win the game", Description: "Just win", achieved_icon: "game/321/win.png", unachieved_icon: "game/321/win.png", progress_stat:null},
                    completed: false, achievement:{id: 102, name: "Win 100 times", Description: "Just over and over again", achieved_icon: "game/321/100wins.png", unachieved_icon: "game/321/100wins.png", progress_stat:{stat_id: 321, stat_name: "wins",min_value: 0, max_value: 100, current_value: 56}},
                   ]}`

# Leaderboards

## Set Score

  Uploads a score as a leaderboard entry

* **URL**

  /leaderboards/set

* **Method:**

  `POST`
  
* **Params**
 
   `Token=[string]`

   `leaderboard_id=[integer]`

   `score=[integer]`


## Attach to leaderboard

  Binds an attachment to a leaderboard entry

* **URL**

  /leaderboards/attach

* **Method:**

  `POST`
  
* **Params**
 
   `Token=[string]`

   `leaderboard_id=[integer]`

   `attachment=[string]`


## Get Leaderboard

  Returns all the leaderboards scores

* **URL**

  /leaderboards/get

* **Method:**

  `GET`
  
* **Params**
 
   `Token=[string]`

   `leaderboard_id=[integer]`

* **Response:**

  * **Content:** `{"entries":[
                    {entry:{id:321, score:100, rank:1}, user:{id:123, username:"StallmanSama"}},
                    {entry:{id:322, score:70, rank:2}, user:{id:424, username:"SuperTux"}},
                    {entry:{id:323, score:60, rank:3}, user:{id:235, username:"GentooMaster"}}
                  ]}`


## Get attachment

  Returns a leadeboard score attachment

* **URL**

  /leaderboards/get_attachment

* **Method:**

  `GET`
  
* **Params**
 
   `Token=[string]`

   `score_id=[integer]`

* **Response:**

  * **Content:** `{"attachment": "REPLAY RAW DATA"}`