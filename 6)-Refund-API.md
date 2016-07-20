# Refund API Signature

Client can request for refund on the transaction 

### POST  /refund

<br/>
Sandbox Url: https://dev-bs.unopay.in/api/v1/ <br/>
Production Url: https://bs.unopay.in/api/v1/
<br/>

**Description:**
This is called from Third Party app server for refund. Expected response contains refund Id , refund status. 

**Request:**
<br/>
**Request Header:** <br/>
x-checksum:  hmac(sha256, (MerchantServerApiKey | {data block in request} | MerchantServerApiKey ))

**Request Body:**
<pre>

{
    "data": {
        "transactionId": "327-146899615357-42053108", 
        "partnerId": "585", 
        "amount": "2.0", 
        "reason": "zvcczgzv", 
        "orderId":"sl"
     }
     "error":null
}
</pre>


**Response:**

HTTP Response Codes:<br/>
200: success. <br/>
400: fail. May be due to checksum issue, Merchant  issue (error block should have message).<br/>
402: declined. May be due to invalid appKey,invalid orderId. <br/>
500: server error. <br/>
501: Not implemented.<br/>
503: Service unavailable/Server Down. <br/>


**Response header:** <br/>
 "x-checksum": asfasfwr5235235 <br/>
{content of data hmac(sha256, (serverApiKey | data | serverApiKey) )}<br/>


**Response body:**  <br/>
<b><i>status</i> </b> field can have following values:
<pre>
REQUESTED
ACCEPTED
IN_PROGRESS
COMPLETED
REJECTED
</pre>


<pre> 
HTTP code 200 success
{
    "data": {
        "refundId": 10, 
        "status": "REQUESTED", 
        "message": "Your refund support request created successfully. Our customer support will get in touch with you shortly."
    }, 
    "error": null, 
}


Error:

400
{

"error": {
   type : "request_failed",
code : "invalid_request"
    "message": "Checksum failure"
  }
} 

404
{
  "error": {
   type : "invalid_data",
code : "invalid_orderid"
    "message": "Order not found"
  }
} 
</pre>


