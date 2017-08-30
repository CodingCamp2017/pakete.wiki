Lieferzeit nach Registrierung

## Return Typ 2 {{'Zeitraum','Zahl'}*}

### **-form-/-to-/AverageDelivery/-grupping-**

getAverageDeliveryTimeByTime[grupping, <<(von,bis)>>] 

### **-form-/-to-/AverageWeight/-grupping-**

getAverageWeightByTime[grupping, <<(von,bis)>>] return {{'Zeitraum',Zahl'}*}

### **-form-/-to-/Registration/-grupping-**

getCountOfRegistrationByTime[Zeitfilter,<<(von,bis)>>] return {{'Zeitraum','Zahl'}*}

### **-form-/-to-/-Tagname-/-grupping-**
-Tagname-
* sender_name
* sender_street
* sender_zip
* sender_city
* receiver_name
* receiver_street
* receiver_zip
* receiver_city
* size (small, normal, big)
* weight (kg, float)

getCountOfKeyValueByTime("Tagname z. B. sender_name", Suchtext, Zeitfilter')return {{'Zeitraum','Zahl'}*}

## Return Typ 3 {{'Zeitraum',{{Ort,Zahl}*}}*}

getCountOfKeyByTime["Tagname z. B. sender_name",Zeitfilter) return{{'Zeitraum',{{Ort,Zahl}*}}*}
getCountOfLacationByTime[Zeitfilter,ByName=False,onlyCurrentLocation=True,onlyUndeliveryed = False,<<(von,bis)>>] return {{'Zeitraum',{{Ort,Zahl}*}}*}

getCountOfCurrendLocationOfPackets() return {{'Text',Zahl}*}
         {'registert': 10799, 'delivery': 3932, 'truck': 137, 'plane': 115, ...
getCountOfCurrendLocationOfPackets(True) return {{'Text',Zahl}}
        {'registert': 11295, 'delivery': 4184, 'Schweinfurt': 1, 'Düsseldorf': 1, ...

