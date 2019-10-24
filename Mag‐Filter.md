## Automatic Features
- One of your characters is still in the world. Please try again in a few minutes. Auto retries and logins in character
- Esc key at character login screen completely exits the client, without any confirmation dialog.
   
   
## Login Complete Message Queue
/mf lcmq add [message]
- Sends all [message] 1 frame after next login complete
/mf lcmq clear
- clears login complete message queue
   
   
## After Login Complete Message Queue
/mf alcmq add [message]
- Sends all [message] [wait] milliseconds after next login complete
/mf alcmq clear
- clears after login complete message queue
/mf alcmq wait set
- Sets the wait time before the queue is executed, in milliseconds
/mf alcmq wait clear
- Resets the wait time before the queue is executed to the default value (3000ms)
   
   
## Login Next Character
/mf lnc set [charactername]
- Logs in [charactername] on next logout
- When this character is logged in, lnc is cleared.
- Clears next login character by index
/mf lnc clear
- clears next login character
- clears next login character by index
   
   
## Login Next Character By Index
/mf lncbi set [index]
- Logs in [index] on next logout
- When this character is logged in, lnc is cleared.
- Clears next login character
/mf lncbi clear
- clears next login character
- clears next login character by index
   
   
## Default Login Character
/mf dlc set
- Sets the default login character on first connection to current logged in char
/mf dlc clear
- Clears the default login character
   
   
## Default Login Character By Index
/mf dlcbi set [value]
- Sets the default login character by index
/mf dlcbi clear
- Clears the default login character by index
   
   
## Server Default Login Character By Index
/mf sdlcbi set [value]
- Sets the default login character by index for this server only
/mf sdlcbi clear
- Clears the default login character by index for this server only
   
   
## Character Selection Screen Frame Rate Limiter
/mf cssmfps [value]
- Character Selection Screen Maximum FPS cannot be less than 10. Set to zero to disable.