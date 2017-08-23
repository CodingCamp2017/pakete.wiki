## Parameter Names of the REST commands:

### Register packet (/register):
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

### Update packet (/packet/<packet_id>/update):
* station
* vehicle (car, foot, plane, rocket, ship, train, truck, center, failed)

### Deliver packet (/packet/<packet_id>/delivered):
