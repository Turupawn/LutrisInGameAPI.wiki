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

* **Response:**

  * **Content:** `{id: 54, type: "INT", name: "golazo", increment_only: true, max_change: 0, min_change: 0, max_value: 100, window: 0, default_value: 0, aggregated: 0, display_name: ""}`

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
                    {id: 101, name: "Perfect clear", Description: "Just win", achieved_icon: "game/321/perfect_clear.png", unachieved_icon: "game/321/perfect_clear_unachieved.png", progress_stat:{stat_id: 321, stat_name: "holas",min_value: 0, max_value: 100, current_value: 56}},
                   ]}`

# Lederboards

## Set Score

  Uploads a score to a leaderboard

* **URL**

  /leaderboards/set

* **Method:**

  `POST`
  
* **Params**
 
   `Token=[string]`

   `leaderboard_id=[integer]`

   `score=[integer]`


## Attach to lederboard

  Binds an attachment to a leaderboard score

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

  * **Content:** `{"entries":[{"id": 101, "name": "Perfect clear", "}]}`


## Get attachment

  Returns a leaderoard score attachment

* **URL**

  /leaderboards/get_attachment

* **Method:**

  `GET`
  
* **Params**
 
   `Token=[string]`

   `score_id=[integer]`

* **Response:**

  * **Content:** `{"attachment": "fsadfsadf"}`