## Port 8001

#### getPacketStatus (/packetStatus/<packet_id>) GET:
##### Status Codes:
- 200:
  - id: packet_id
  - packetRegistrationTime: timestamp
  - size
  - weight
  - sender_name
  - sender_street
  - sender_zip
  - sender_city
  - receiver_name
  - receiver_street
  - receiver_zip
  - receiver_city
  - deliveryTime: timestamp, only available if packet was delivered
  - stations: list of {time:timestamp, location:updated_location, vehicle:type_of_transport}
- 404: Invalid Packet id
  - {error:"Packet not found"} If packet_id matches the uuid format but no packet was found
  - {message:"Invalid value: <packet_id> for key packet_id", type:"invalid key", key:"packet_id"}: If packet_id does not match the uuid format