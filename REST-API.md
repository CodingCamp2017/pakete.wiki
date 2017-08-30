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
#### Status Codes:
- 200 ({id:packet_id}): Packet registered
- 400 InvalidAction: A key is missing or has invalid value
  - {message:err_specific_msg, type:"invalid key", key:invalid_key}: Key has invalid value
  - {message:err_specific_msg, type:"key not found", ky:missing_key}: A Key is missing
  - {message:err_specific_msg, type:"no data found"}: Neither json nor form data was found in the request
- 404: Invalid key packet_id
- 504 ({error:err_specific_msg}): The service encountered a problem with kafka

### Update packet (/packet/<packet_id>/update):
* station
* vehicle (car, foot, plane, rocket, ship, train, truck, center, failed)
#### Status Codes:
- 200 ({}): Packet status updated
- 400 InvalidAction: A key is missing or has invalid value
  - {message:err_specific_msg, type:"invalid key", key:invalid_key}: Key has invalid value
  - {message:err_specific_msg, type:"key not found", key:missing_key}: A Key is missing
  - {message:err_specific_msg, type:"no data found"}: Neither json nor form data was found in the request
- 404: Invalid key packet_id
- 504 ({error:err_specific_msg}): The service encountered a problem with kafka

### Deliver packet (/packet/<packet_id>/delivered):
#### Status Codes:
- 200 ({}): Packet marked as delivered
- 400 InvalidAction: A key is missing or has invalid value
  - {message:err_specific_msg, type:"invalid key", key:invalid_key}: Key has invalid value
- 404: Invalid key packet_id
- 504 ({error:err_specific_msg}): The service encountered a problem with kafka
