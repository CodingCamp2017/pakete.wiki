Lieferzeit nach Registrierung

## Return Typ 2 {{'Zeitraum','Zahl'}*}

### **-form-/-to-/average_delivery/-grupping-**

getAverageDeliveryTimeByTime[grupping, <<(von,bis)>>] 

### **-form-/-to-/average_weight/-grupping-**

getAverageWeightByTime[grupping, <<(von,bis)>>] return {{'Zeitraum',Zahl'}*}

### **-form-/-to-/registration/-grupping-**

getCountOfRegistrationByTime[Zeitfilter,<<(von,bis)>>] return {{'Zeitraum','Zahl'}*}

### **-form-/-to-/-Tagname-/Suchtext/-grupping-** (optional)
-Tagname-
* sender_name
* sender_street
* sender_zip
* sender_city
* receiver_name
* receiver_street
* receiver_zip
* receiver_city
* size 
* weight 

getCountOfKeyValueByTime("Tagname z. B. sender_name", Suchtext, Zeitfilter')return {{'Zeitraum','Zahl'}*}

## Return Typ 3 {{'Zeitraum',{{Ort,Zahl}*}}*}

### **-form-/-to-/-Tagname-/-grupping-**

getCountOfKeyByTime["Tagname z. B. sender_name",Zeitfilter) return{{'Zeitraum',{{Ort,Zahl}*}}*}

### **-form-/-to-/location_vehicle_currend/-grupping-**

getCountOfLacationByTime[Zeitfilter,ByName=False,onlyCurrentLocation=True,onlyUndeliveryed = False,<<(von,bis)>>] 

### **-form-/-to-/location_vehicle_alltime/-grupping-**

getCountOfLacationByTime[Zeitfilter,ByName=False,onlyCurrentLocation=False,onlyUndeliveryed = False,<<(von,bis)>>] 

### **-form-/-to-/location_address_currend/-grupping-**

getCountOfLacationByTime[Zeitfilter,ByName=True,onlyCurrentLocation=True,onlyUndeliveryed = False,<<(von,bis)>>] 

### **-form-/-to-/location_address_alltime/-grupping-**

getCountOfLacationByTime[Zeitfilter,ByName=True,onlyCurrentLocation=False,onlyUndeliveryed = False,<<(von,bis)>>] 

## Return Typ 1 {{'Text',Zahl}*}

getCountOfCurrendLocationOfPackets() return {{'Text',Zahl}*}
         {'registert': 10799, 'delivery': 3932, 'truck': 137, 'plane': 115, ...
getCountOfCurrendLocationOfPackets(True) return {{'Text',Zahl}}
        {'registert': 11295, 'delivery': 4184, 'Schweinfurt': 1, 'Düsseldorf': 1, ...

