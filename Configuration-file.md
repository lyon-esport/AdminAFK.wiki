# config/connect_bdd.php
* `$servername = "127.0.0.1";`           //database IP of eBot **REQUIRED**
* `$dbname = "ebotv3";	`	         //database name of eBot **REQUIRED**
* `$username = "ebotv3";`                //database username of eBot **REQUIRED**
* `$password = "ebotv3";`		 //database password of eBot **REQUIRED**
* `$servername_user = "127.0.0.1";`  //database IP of AdminAFK **REQUIRED**
* `$dbname_user = "ebotv3";`         //database name of AdminAFK **REQUIRED** 
* `$username_user = "ebotv3";`       //database user of AdminAFK **REQUIRED**
* `$password_user = "ebotv3";`	     //database password of AdminAFK **REQUIRED**
# config/other.php
* `$ip_ebot = "http://192.168.0.33/";`               //URL of web eBot example : http://192.168.0.33/ 
* `$header_redirect = "http://localhost/adminafk/";` //Path of folder adminafk example : http://localhost/adminafk/ **REQUIRED**
* `$glyphicon = "images/les.png";`                   //Path of your glyphicon example : images/adminafk_glyph.png
* `$main_logo = "images/512x512-lyonesport.jpg";`    //Path of your organization logo example : images/512x512-adminafk.jpg
* `$sponsorleftlogo = "images/512x512-lyonesport.jpg";` //Path of your sponsor 1 logo example : images/512x512-adminafk.jpg
* `$sponsorrightlogo = "images/512x512-lyonesport.jpg";` //Path of your sponsor 2 logo example : images/512x512-adminafk.jpg
# config/match_ebot.php
* `$rules = "esl5on5";`         //Default name of cfg matchs example : esl5on5
* `$ebot_pass = "AdminAFK";`	//Default password of match example : AdminAFK
* `$overtime_mmr = "3";`        // Maximum round overtime value : 3 or 5
* `$overtime_money = "16000";`  // Money during the overtime example : 10000
# config/toornament.php
* `$api_key = 'YiRjFu7FHnMM-0VjEsH-CjTikldyp4U4nh0fRD6lLKw';`                                 //API Key **REQUIRED FOR TOORNAMENT FEATURES ONLY**
* `$client_id = 'ba3f40578cabe623f28679ec3ewtheqnkgu8c4wkwggg04kcg8cswsg000ss8wggskgc4o444';` // Client id **REQUIRED FOR TOORNAMENT FEATURES ONLY**
* `$client_secret = '2xl9uy9e8lk4k8gw8oow8kwsww8g8kks84cowcgww0sokok440';`                    // Client secret **REQUIRED FOR TOORNAMENT FEATURES ONLY**
* `$default_id_toornament = '1329897942826893312';`                                           //Default id of your toornament
# file/server.txt
* Format : <Ip_server>;<Name_server>;<RCON_password>;<GOTV_IP>
* Example :   
`172.16.100.101:27015;Server 1;Password1;172.16.100.101:27016`  
`172.16.100.102:27015;Server 2;Password2;172.16.100.102:27016`  
`172.16.100.103:27015;Server 3;Password3;172.16.100.103:27016`  
# file/team.txt
* Format : <Name_Team>;<Shorthandle_Team>;<ISO_Flag>;<Website_URL>
* All ISO code : http://www.tobyscs.com/csgo-custom-team-logos-flags/
* Example :   
`Name Team 1;Shorthandle Team 1;FR;www.google.com`  
`Name Team 2;Shorthandle Team 2;FR;www.google.fr`  
`Name Team 3;Shorthandle Team 3;DE;www.google.de`  