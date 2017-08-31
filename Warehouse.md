Lieferzeit nach Registrierung
## Return Type 1 {{'Text',Zahl}*}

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

## Return Type 2 {{'Zeitraum','Zahl'}*}

### **-from-/-to-/average_delivery/-grouping-**

getAverageDeliveryTimeByTime[grouping, <<(from,to)>>] 

### **-from-/-to-/average_weight/-grouping-**

getAverageWeightByTime[grouping, <<(from,to)>>] return {{'Zeitraum',Zahl'}*}

### **-from-/-to-/registration/-grouping-**

getCountOfRegistrationByTime[grouping,<<(from,to)>>] return {{'Zeitraum','Zahl'}*}

### **-from-/-to-/-Tagname-/-Suchtext-/-grouping-** (optional)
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


getCountOfKeyValueByTime("Tagname z. B. sender_name", Suchtext, grouping')return {{'Zeitraum','Zahl'}*}




## Return Type 3 {{'Zeitraum',{{Ort,Zahl}*}}*}

### **-from-/-to-/-Tagname-/-grouping-**

getCountOfKeyByTime["Tagname z. B. sender_name",grouping) return{{'Zeitraum',{{Ort,Zahl}*}}*}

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

### **-from-/-to-/location_vehicle_current/-grouping-**

getCountOfLacationByTime[grouping,ByName=False,onlyCurrentLocation=True,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/location_vehicle_alltime/-grouping-**

getCountOfLacationByTime[grouping,ByName=False,onlyCurrentLocation=False,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/location_address_current/-grouping-**

getCountOfLacationByTime[grouping,ByName=True,onlyCurrentLocation=True,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/location_address_alltime/-grouping-**

getCountOfLacationByTime[grouping,ByName=True,onlyCurrentLocation=False,onlyUndeliveryed = False,<<(from,to)>>] 

### **-from-/-to-/timespent_in_vehicle/-grouping-**

getTimespentInByTime[grouping,False, <<(from,to)>>]

### **-from-/-to-/timespent_in_address/-grouping-**

getTimespentInByTime[grouping,True, <<(from,to)>>]

