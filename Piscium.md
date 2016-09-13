## Usage
Send GET request to certain url.

### Refresh Confirm
(example) `http://(ip)/refresh_confirm/status.json`

### Set Port
Set ON/OFF of each port.  
(example) `http://(ip)/setPort/status.json?P01=0&P02=1`

### Set Constellation Name
Change names of pin used in communication.  
(example) `http://(ip)/setConstellationName/status.json?p01=And&p02=Aql...`

### All Set
Set all port ON.  
(example) `http://(ip)/allSet/status.json`

### All Clear
Set all port OFF.  
(example) `http://(ip)/allClear/status.json`