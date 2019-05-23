API contract & description  
Controller at  host:/foreign_exchange

|POST |/create|
|:---|:----|
|Description|create new foreign exchange|
|Required body|{<br>date =[date]<br>exchangeRate ={<br>&nbsp;&nbsp;&nbsp;exchangeFrom =string<br>&nbsp;&nbsp;&nbsp;exchangeTo =string<br>&nbsp;&nbsp;&nbsp;rate =double<br>&nbsp;&nbsp;&nbsp;}<br>}|
|Success Response|Code:200|

|GET |/find_by_date|
|:---|:----|
|Description|find and show foreign exchange by date<br> and show all exchange rate's rates and average|
|Required param| (Date)date|
|Success Response|Code:200<br>Content:<br>{<br>date = date[]<br>exchangeFrom=string[]<br>exchangeTo=string[]<br>rate=double[]<br>}|

|GET |/recent_exchange_rate|
|:---|:----|
|Description|find and show 7 most recent foreign exchange<br> and show average and varience|
|Required param| null|
|Success Response|Code:200<br>Content:<br>{<br>average = double<br>varience = double<br>date = date[]<br>rate=double[]<br>}|

|GET |/add_exchange_rate|
|:---|:----|
|Description|add new exchange rate to all foreign exchange|
|Required param| exchangeFrom= string<br>exchangeTo=string|
|Success Response|Code:200|

|GET |/delete|
|:---|:----|
|Description|delete a matching exchange rate from all foreign exchange|
|Required param| exchangeFrom= string<br>exchangeTo=string|
|Success Response|Code:200|