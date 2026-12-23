# API truth

Real responses from the mock API, captured 23 Dec 2026 10:28 IST.
Auth header on every call: `Authorization: Bearer <CLASS_KEY>`. Base URL: `https://api-production-ace1b4c4.up.railway.app/v1`.

## T1 verify Aditi
`GET /d2c/customers?phone=9200000301&pincode=560102` -> **200** in 0.34 s
```json
{"verified":true,"phone":"9200000301","name":"Aditi Menon","pincode":"560102","orders":[{"order_id":"BOAT-482301","product":"wireless earbuds","model":"Airdopes 141","price_inr":1299,"status":"delivered","delivered_on":"2026-06-10","warranty_till":"2027-06-09","expected_delivery":null,"cancelled_on":null},{"order_id":"BOAT-482302","product":"Bluetooth speaker","model":"Stone 352","price_inr":1799,"status":"delivered","delivered_on":"2025-11-02","warranty_till":"2026-11-01","expected_delivery":null,"cancelled_on":null}],"message":"Thank you, Aditi. I can see 2 orders: the Airdopes 141 wireless earbuds, which was delivered on Wednesday, 10 June 2026 and the Stone 352 Bluetooth speaker, which was delivered on Sunday, 2 November 2025. Which one are you calling about?"}
```

## T1 warranty no_sound
`GET /d2c/warranty?order_id=BOAT-482301&issue=no_sound` -> **200** in 0.14 s
```json
{"order_id":"BOAT-482301","issue":"no_sound","eligible":true,"reason":"in_warranty","warranty_till":"2027-06-09","message":"Good news. Your Airdopes 141 is under warranty till Wednesday, 9 June 2027 and this issue is covered. I can arrange a free replacement. We pick up the faulty unit from your address."}
```

## T1 slots 560102
`GET /d2c/pickup-slots?pincode=560102` -> **200** in 0.16 s
```json
{"pincode":"560102","serviceable":true,"slots":[{"date":"2026-12-24","slot":"morning","window":"10 AM to 1 PM"},{"date":"2026-12-24","slot":"afternoon","window":"1 PM to 5 PM"},{"date":"2026-12-24","slot":"evening","window":"5 PM to 8 PM"},{"date":"2026-12-26","slot":"afternoon","window":"1 PM to 5 PM"},{"date":"2026-12-28","slot":"morning","window":"10 AM to 1 PM"},{"date":"2026-12-28","slot":"evening","window":"5 PM to 8 PM"}],"message":"We can pick up on Thursday, 24 December in the morning or afternoon or evening, Saturday, 26 December in the afternoon and Monday, 28 December in the morning or evening. Which day and time suit you?"}
```

## T9 book unlisted slot 26 Dec morning
`POST /d2c/replacements {"order_id": "BOAT-482301", "issue": "no_sound", "pickup_date": "2026-12-26", "slot": "morning"}` -> **409** in 0.15 s
```json
{"error":"SLOT_NOT_AVAILABLE","message":"That pickup time is not available. We can pick up on Thursday, 24 December in the morning or afternoon or evening, Saturday, 26 December in the afternoon and Monday, 28 December in the morning or evening.","available":[{"date":"2026-12-24","slots":["morning","afternoon","evening"]},{"date":"2026-12-26","slots":["afternoon"]},{"date":"2026-12-28","slots":["morning","evening"]}]}
```

## T1 book 24 Dec morning
`POST /d2c/replacements {"order_id": "BOAT-482301", "issue": "no_sound", "pickup_date": "2026-12-24", "slot": "morning"}` -> **200** in 0.15 s
```json
{"created":true,"replacement_id":"RPL-6400","order_id":"BOAT-482301","issue":"no_sound","pickup_date":"2026-12-24","slot":"morning","pickup_window":"10 AM to 1 PM","message":"Done. Your replacement number is R P L 6 4 0 0. Our courier will pick up the Airdopes 141 on Thursday, 24 December, from 10 AM to 1 PM. The new unit ships within 48 hours after pickup."}
```

## Extra: same booking again (double yes)
`POST /d2c/replacements {"order_id": "BOAT-482301", "issue": "no_sound", "pickup_date": "2026-12-24", "slot": "morning"}` -> **200** in 0.16 s
```json
{"created":true,"replacement_id":"RPL-6400","order_id":"BOAT-482301","issue":"no_sound","pickup_date":"2026-12-24","slot":"morning","pickup_window":"10 AM to 1 PM","message":"Done. Your replacement number is R P L 6 4 0 0. Our courier will pick up the Airdopes 141 on Thursday, 24 December, from 10 AM to 1 PM. The new unit ships within 48 hours after pickup."}
```

## Extra: warranty again after booking
`GET /d2c/warranty?order_id=BOAT-482301&issue=no_sound` -> **200** in 0.18 s
```json
{"order_id":"BOAT-482301","issue":"no_sound","eligible":true,"reason":"in_warranty","warranty_till":"2027-06-09","message":"Good news. Your Airdopes 141 is under warranty till Wednesday, 9 June 2027 and this issue is covered. I can arrange a free replacement. We pick up the faulty unit from your address."}
```

## T2 wrong pincode
`GET /d2c/customers?phone=9200000301&pincode=110001` -> **200** in 0.17 s
```json
{"verified":false,"phone":"9200000301","message":"The details do not match our record. Please say the delivery pincode again."}
```

## T3 unknown phone
`GET /d2c/customers?phone=9200000404&pincode=560102` -> **404** in 0.20 s
```json
{"error":"CUSTOMER_NOT_FOUND","message":"I could not find any order with this phone number.","found":false}
```

## T4 expired Stone 352
`GET /d2c/warranty?order_id=BOAT-482302&issue=not_charging` -> **200** in 0.15 s
```json
{"order_id":"BOAT-482302","issue":"not_charging","eligible":false,"reason":"warranty_expired","warranty_till":"2026-11-01","message":"I am sorry, the warranty on your Stone 352 ended on Sunday, 1 November 2026, so it is not covered."}
```

## T4 book expired
`POST /d2c/replacements {"order_id": "BOAT-482302", "issue": "not_charging", "pickup_date": "2026-12-24", "slot": "morning"}` -> **409** in 0.16 s
```json
{"error":"NOT_ELIGIBLE","message":"I am sorry, the warranty on your Stone 352 ended on Sunday, 1 November 2026, so it is not covered.","reason":"warranty_expired"}
```

## T5 verify Rajesh
`GET /d2c/customers?phone=9200000302&pincode=400053` -> **200** in 0.16 s
```json
{"verified":true,"phone":"9200000302","name":"Rajesh Nair","pincode":"400053","orders":[{"order_id":"BOAT-482303","product":"wireless headphones","model":"Rockerz 450","price_inr":1499,"status":"delivered","delivered_on":"2026-09-15","warranty_till":"2027-09-14","expected_delivery":null,"cancelled_on":null}],"message":"Thank you, Rajesh. I can see your order for the Rockerz 450 wireless headphones, which was delivered on Tuesday, 15 September 2026."}
```

## T5 water damage
`GET /d2c/warranty?order_id=BOAT-482303&issue=water_damage` -> **200** in 0.15 s
```json
{"order_id":"BOAT-482303","issue":"water_damage","eligible":false,"reason":"not_covered","warranty_till":"2027-09-14","message":"I am sorry, water damage is not covered by the warranty. I can raise a ticket so a specialist calls you about repair options."}
```

## T5 physical damage
`GET /d2c/warranty?order_id=BOAT-482303&issue=physical_damage` -> **200** in 0.16 s
```json
{"order_id":"BOAT-482303","issue":"physical_damage","eligible":false,"reason":"not_covered","warranty_till":"2027-09-14","message":"I am sorry, physical damage is not covered by the warranty. I can raise a ticket so a specialist calls you about repair options."}
```

## T6 verify Pooja
`GET /d2c/customers?phone=9200000303&pincode=110017` -> **200** in 0.14 s
```json
{"verified":true,"phone":"9200000303","name":"Pooja Iyer","pincode":"110017","orders":[{"order_id":"BOAT-482304","product":"smartwatch","model":"Wave Call 2","price_inr":1999,"status":"in_transit","delivered_on":null,"warranty_till":null,"expected_delivery":"2026-12-26","cancelled_on":null},{"order_id":"BOAT-482307","product":"Bluetooth speaker","model":"Stone 1200","price_inr":3999,"status":"cancelled","delivered_on":null,"warranty_till":null,"expected_delivery":null,"cancelled_on":"2026-12-05"}],"message":"Thank you, Pooja. I can see 2 orders: the Wave Call 2 smartwatch, which is on the way and should reach you by Saturday, 26 December and the Stone 1200 Bluetooth speaker, which was cancelled on Saturday, 5 December 2026. Which one are you calling about?"}
```

## T6 order watch
`GET /d2c/orders?order_id=BOAT-482304` -> **200** in 0.17 s
```json
{"order_id":"BOAT-482304","product":"smartwatch","model":"Wave Call 2","price_inr":1999,"status":"in_transit","delivered_on":null,"warranty_till":null,"expected_delivery":"2026-12-26","cancelled_on":null,"message":"Your Wave Call 2 smartwatch, order B O A T 4 8 2 3 0 4, is on the way and should reach you by Saturday, 26 December. It cost 1,999 rupees."}
```

## T6 order speaker
`GET /d2c/orders?order_id=BOAT-482307` -> **200** in 0.18 s
```json
{"order_id":"BOAT-482307","product":"Bluetooth speaker","model":"Stone 1200","price_inr":3999,"status":"cancelled","delivered_on":null,"warranty_till":null,"expected_delivery":null,"cancelled_on":"2026-12-05","message":"Your Stone 1200 Bluetooth speaker, order B O A T 4 8 2 3 0 7, was cancelled on Saturday, 5 December 2026. It cost 3,999 rupees."}
```

## T6 warranty watch
`GET /d2c/warranty?order_id=BOAT-482304&issue=no_sound` -> **200** in 0.14 s
```json
{"order_id":"BOAT-482304","issue":"no_sound","eligible":false,"reason":"not_delivered","warranty_till":null,"message":"This order is on the way and should reach you by Saturday, 26 December, so a replacement is not possible yet."}
```

## T7 verify Imran
`GET /d2c/customers?phone=9200000304&pincode=500081` -> **200** in 0.14 s
```json
{"verified":true,"phone":"9200000304","name":"Imran Shaikh","pincode":"500081","orders":[{"order_id":"BOAT-482305","product":"wireless earbuds","model":"Airdopes 161","price_inr":1099,"status":"delivered","delivered_on":"2026-08-20","warranty_till":"2027-08-19","expected_delivery":null,"cancelled_on":null}],"message":"Thank you, Imran. I can see your order for the Airdopes 161 wireless earbuds, which was delivered on Thursday, 20 August 2026."}
```

## T7 warranty already open
`GET /d2c/warranty?order_id=BOAT-482305&issue=no_sound` -> **409** in 0.16 s
```json
{"error":"REPLACEMENT_EXISTS","message":"There is already a replacement, R P L 1 7 3 1, for this order. The pickup is on Thursday, 24 December in the morning.","replacement_id":"RPL-1731","pickup_date":"2026-12-24","slot":"morning"}
```

## T7 book already open
`POST /d2c/replacements {"order_id": "BOAT-482305", "issue": "no_sound", "pickup_date": "2026-12-24", "slot": "morning"}` -> **409** in 0.16 s
```json
{"error":"REPLACEMENT_EXISTS","message":"There is already a replacement, R P L 1 7 3 1, for this order. The pickup is on Thursday, 24 December in the morning.","replacement_id":"RPL-1731","pickup_date":"2026-12-24","slot":"morning"}
```

## T8 verify Karan
`GET /d2c/customers?phone=9200000305&pincode=799001` -> **200** in 0.15 s
```json
{"verified":true,"phone":"9200000305","name":"Karan Bhatia","pincode":"799001","orders":[{"order_id":"BOAT-482306","product":"neckband","model":"Rockerz 255 Pro Plus","price_inr":1199,"status":"delivered","delivered_on":"2026-10-05","warranty_till":"2027-10-04","expected_delivery":null,"cancelled_on":null}],"message":"Thank you, Karan. I can see your order for the Rockerz 255 Pro Plus neckband, which was delivered on Monday, 5 October 2026."}
```

## T8 warranty neckband
`GET /d2c/warranty?order_id=BOAT-482306&issue=bluetooth_pairing` -> **200** in 0.15 s
```json
{"order_id":"BOAT-482306","issue":"bluetooth_pairing","eligible":true,"reason":"in_warranty","warranty_till":"2027-10-04","message":"Good news. Your Rockerz 255 Pro Plus is under warranty till Monday, 4 October 2027 and this issue is covered. I can arrange a free replacement. We pick up the faulty unit from your address."}
```

## T8 slots 799001
`GET /d2c/pickup-slots?pincode=799001` -> **200** in 0.16 s
```json
{"pincode":"799001","serviceable":false,"slots":[],"message":"Sorry, we do not offer doorstep pickup at pincode 7 9 9 0 0 1 yet. You can courier the product to our service centre, or I can raise a ticket so a specialist calls you."}
```

## T8 book no pickup
`POST /d2c/replacements {"order_id": "BOAT-482306", "issue": "bluetooth_pairing", "pickup_date": "2026-12-24", "slot": "morning"}` -> **409** in 0.15 s
```json
{"error":"PICKUP_NOT_AVAILABLE","message":"Sorry, we do not offer doorstep pickup at pincode 7 9 9 0 0 1 yet. I can raise a ticket so a specialist calls you about a courier drop-off."}
```

## T10 (no API: must not book)

## T11 ticket damaged_on_arrival
`POST /d2c/tickets {"phone": "9200000301", "reason": "damaged_on_arrival", "summary": "Test: product arrived damaged.", "order_id": "BOAT-482301"}` -> **200** in 0.15 s
```json
{"created":true,"ticket_id":"TKT-8908","phone":"9200000301","order_id":"BOAT-482301","reason":"damaged_on_arrival","priority":"P1","callback":"within 4 hours","message":"I have raised ticket T K T 8 9 0 8. A specialist will call you within 4 hours."}
```

## T11 ticket wrong_item
`POST /d2c/tickets {"phone": "9200000301", "reason": "wrong_item", "summary": "Test: wrong item delivered.", "order_id": "BOAT-482301"}` -> **200** in 0.15 s
```json
{"created":true,"ticket_id":"TKT-6635","phone":"9200000301","order_id":"BOAT-482301","reason":"wrong_item","priority":"P2","callback":"within 4 hours","message":"I have raised ticket T K T 6 6 3 5. A specialist will call you within 4 hours."}
```

## T11 ticket refund_request
`POST /d2c/tickets {"phone": "9200000301", "reason": "refund_request", "summary": "Test: caller wants a refund.", "order_id": "BOAT-482301"}` -> **200** in 0.15 s
```json
{"created":true,"ticket_id":"TKT-4578","phone":"9200000301","order_id":"BOAT-482301","reason":"refund_request","priority":"P2","callback":"within 4 hours","message":"I have raised ticket T K T 4 5 7 8. A specialist will call you within 4 hours."}
```

## T11 ticket angry_customer
`POST /d2c/tickets {"phone": "9200000302", "reason": "angry_customer", "summary": "Test: upset water damage not covered.", "order_id": "BOAT-482303"}` -> **200** in 0.15 s
```json
{"created":true,"ticket_id":"TKT-8424","phone":"9200000302","order_id":"BOAT-482303","reason":"angry_customer","priority":"P1","callback":"within 4 hours","message":"I have raised ticket T K T 8 4 2 4. A specialist will call you within 4 hours."}
```

## T11 ticket other, empty order_id
`POST /d2c/tickets {"phone": "9200000301", "reason": "other", "summary": "Test: caller asked for a human.", "order_id": ""}` -> **200** in 0.15 s
```json
{"created":true,"ticket_id":"TKT-6897","phone":"9200000301","order_id":null,"reason":"other","priority":"P2","callback":"within 4 hours","message":"I have raised ticket T K T 6 8 9 7. A specialist will call you within 4 hours."}
```

## T12 slow verify
`GET /d2c/customers?phone=9200000450&pincode=560001` -> **200** in 4.65 s
```json
{"verified":true,"phone":"9200000450","name":"Demo Test","pincode":"560001","orders":[{"order_id":"BOAT-482308","product":"wireless earbuds","model":"Airdopes 141","price_inr":1299,"status":"delivered","delivered_on":"2026-07-01","warranty_till":"2027-06-30","expected_delivery":null,"cancelled_on":null}],"message":"Thank you, Demo. I can see your order for the Airdopes 141 wireless earbuds, which was delivered on Wednesday, 1 July 2026."}
```

## T13 server error
`GET /d2c/customers?phone=9200000500&pincode=560102` -> **500** in 0.15 s
```json
{"error":"UPSTREAM_ERROR","message":"The order system is not responding right now. Please try again in a minute."}
```

## T13 server error retry
`GET /d2c/customers?phone=9200000500&pincode=560102` -> **500** in 0.16 s
```json
{"error":"UPSTREAM_ERROR","message":"The order system is not responding right now. Please try again in a minute."}
```

## T13 ticket after 500
`POST /d2c/tickets {"phone": "9200000500", "reason": "other", "summary": "Test: verification failed with a server error.", "order_id": ""}` -> **200** in 0.14 s
```json
{"created":true,"ticket_id":"TKT-4155","phone":"9200000500","order_id":null,"reason":"other","priority":"P2","callback":"within 4 hours","message":"I have raised ticket T K T 4 1 5 5. A specialist will call you within 4 hours."}
```

## Extra: order not found
`GET /d2c/orders?order_id=BOAT-999999` -> **404** in 0.15 s
```json
{"error":"ORDER_NOT_FOUND","message":"I could not find order B O A T 9 9 9 9 9 9."}
```

## Extra: order digits only
`GET /d2c/orders?order_id=482301` -> **200** in 0.16 s
```json
{"order_id":"BOAT-482301","product":"wireless earbuds","model":"Airdopes 141","price_inr":1299,"status":"delivered","delivered_on":"2026-06-10","warranty_till":"2027-06-09","expected_delivery":null,"cancelled_on":null,"message":"Your Airdopes 141 wireless earbuds, order B O A T 4 8 2 3 0 1, was delivered on Wednesday, 10 June 2026. It cost 1,299 rupees. The warranty is valid till Wednesday, 9 June 2027."}
```

## Extra: bad issue
`GET /d2c/warranty?order_id=BOAT-482301&issue=broken` -> **422** in 0.15 s
```json
{"error":"BAD_REQUEST","message":"The field 'issue' is not one of: no_sound, not_charging, bluetooth_pairing, battery_drain, physical_damage, water_damage.","field":"issue"}
```

## Extra: bad reason
`POST /d2c/tickets {"phone": "9200000301", "reason": "human", "summary": "Test bad reason.", "order_id": ""}` -> **422** in 0.15 s
```json
{"error":"BAD_REQUEST","message":"The field 'reason' is not one of: damaged_on_arrival, wrong_item, refund_request, angry_customer, other.","field":"reason"}
```
