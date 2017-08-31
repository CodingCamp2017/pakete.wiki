Lieferzeit nach Registrierung
## Return Typ 1 {{'Text',Zahl}*}

### **-from-/-to-/-Tagname-**

getCountOfKey(Tagname)
-Tagname-
* (sender_name)
* sender_street
* sender_zip
* sender_city
* (receiver_name)
* receiver_street
* receiver_zip
* receiver_city
* size 
* (weight) 

### **-from-/-to-/location_vehicle_current**

getCountOfcurrentLocationOfPackets() return {{'Text',Zahl}*}
         
      {'registert': 10799, 'delivery': 3932, 'truck': 137, 'plane': 115, ...

### **-from-/-to-/location_address_current**

getCountOfcurrentLocationOfPackets(True) return {{'Text',Zahl}}
        
       {'registert': 11295, 'delivery': 4184, 'Schweinfurt': 1, 'Düsseldorf': 1, ...

### **-from-/-to-/timespent_in_vehicle/**

getTimespentIn(False,<<(from,to)>>)

### **-from-/-to-/timespent_in_address/**

getTimespentIn(True,<<(from,to)>>)

## Return Typ 2 {{'Zeitraum','Zahl'}*}

### **-from-/-to-/average_delivery/-groupping-**

getAverageDeliveryTimeByTime[groupping, <<(from,to)>>] 

### **-from-/-to-/average_weight/-groupping-**

getAverageWeightByTime[groupping, <<(from,to)>>] return {{'Zeitraum',Zahl'}*}

### **-from-/-to-/registration/-groupping-**

getCountOfRegistrationByTime[groupping,<<(from,to)>>] return {{'Zeitraum','Zahl'}*}

### **-from-/-to-/-Tagname-/-Suchtext-/-groupping-** (optional)
-Tagname-
* (sender_name)
* sender_street
* sender_zip
* sender_city
* (receiver_name)
* receiver_street
* receiver_zip
* receiver_city
* (size) 
* (weight) 

-Suchtext- 

Frei wählbar


getCountOfKeyValueByTime("Tagname z. B. sender_name", Suchtext, groupping')return {{'Zeitraum','Zahl'}*}




## Return Typ 3 {{'Zeitraum',{{Ort,Zahl}*}}*}

### **-from-/-to-/-Tagname-/-groupping-**

getCountOfKeyByTime["Tagname z. B. sender_name",groupping) return{{'Zeitraum',{{Ort,Zahl}*}}*}

-Tagname-
* (sender_name)
* sender_street
* sender_zip
* sender_city
* (receiver_name)
* receiver_street
* receiver_zip
* receiver_city
* size 
* (weight) 

### **-from-/-to-/location_vehicle_current/-groupping-**

getCountOfLacationByTime[groupping,ByName=False,onlyCurrentLocation=True,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/location_vehicle_alltime/-groupping-**

getCountOfLacationByTime[groupping,ByName=False,onlyCurrentLocation=False,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/location_address_current/-groupping-**

getCountOfLacationByTime[groupping,ByName=True,onlyCurrentLocation=True,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/location_address_alltime/-groupping-**

getCountOfLacationByTime[groupping,ByName=True,onlyCurrentLocation=False,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/timespent_in_vehicle/-groupping-**

getTimespentInByTime[groupping,False, <<(from,to)>>]

### **-from-/-to-/timespent_in_address/-groupping-**

getTimespentInByTime[groupping,True, <<(from,to)>>]

